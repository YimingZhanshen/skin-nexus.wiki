# Union 联盟模块

**本文引用的文件**
- [union_boot.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go)
- [config.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go)
- [inbound.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go)
- [outbound.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go)
- [oauth2grant.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/oauth2grant.go)
- [signer.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/signer.go)
- [verify.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go)
- [adminapi_union.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go)
- [webapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webapi/webapi.go)
- [store_union.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/union.go)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件与职责边界](#核心组件与职责边界)
4. [系统架构总览](#系统架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [热开关机制与配置](#热开关机制与配置)
8. [典型使用场景](#典型使用场景)
9. [常见问题排查](#常见问题排查)
10. [结论](#结论)

## 简介
SkinNexus Union 联盟模块用于连接 hub（主站）与 member（成员站），实现多站点共享纹理签名、玩家信息同步、OAuth2 grant 令牌以及黑名单等能力。模块默认关闭：未启用时所有 Union 路由返回 404，不暴露任何网络表面；启用后才装配 Outbound、Signer、API、Grantor 等组件。

该模块的 wire 契约冻结：成员列表、同步消息、签名格式不得随意改名或重排字段。即使 hub 侧出现非标准编码，Outbound 也通过宽松解码兼容，但对外导出字段和协议名称保持冻结。

## 项目结构
Union 相关代码集中在 server 子仓库中：

```mermaid
graph TB
    subgraph "服务启动层"
        Boot["union_boot.go<br/>装配 unionStack、热开关"]
    end

    subgraph "Union 核心"
        Config["config.go<br/>配置、常量、错误"]
        Inbound["inbound.go<br/>hub→member 受保护接口"]
        Outbound["outbound.go<br/>member→hub HTTP 客户端"]
        OAuth["oauth2grant.go<br/>OAuth2 grant 令牌构建器"]
        Signer["signer.go<br/>分布式纹理签名密钥"]
        Verify["verify.go<br/>Hub 消息验签中间件"]
    end

    subgraph "管理面与业务面"
        Admin["adminapi/union.go<br/>运维操作、诊断、黑名单代理"]
        Web["webapi/webapi.go<br/>玩家创建后异步广播"]
        Store["store/union.go<br/>UUID 映射与角色查询"]
    end

    Boot --> Config
    Boot --> Outbound
    Boot --> Signer
    Boot --> Inbound
    Boot --> OAuth
    Admin --> Inbound
    Web --> Outbound
    Inbound --> Store
```

**图表来源**
- [union_boot.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L1-L120)
- [config.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L1-L120)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L1-L120)
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L1-L120)
- [oauth2grant.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/oauth2grant.go#L1-L80)
- [signer.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/signer.go#L1-L80)
- [verify.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go#L1-L80)
- [adminapi_union.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go#L1-L80)
- [webapi.go:100-160](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webapi/webapi.go#L100-L160)
- [store_union.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/union.go#L1-L60)

**章节来源**
- [union_boot.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L1-L120)
- [config.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L1-L120)

## 核心组件与职责边界

| 组件 | 主要职责 | 关键输入 | 关键输出 / 副作用 | 是否可禁用 |
|---|---|---|---|---|
| `Config` | 定义 Union 开关、hub 地址、member_key、签名公钥、邮箱查询模式、超时等配置 | 环境变量、options、配置文件 | `Validate()`、超时解析、hub origin 解析 | 是，`Enabled=false` 时整体失效 |
| `Outbound` | member→hub 的 HTTP 客户端；发送 member_key、拉取服务器列表、私钥、OAuth2 backend key、黑名单等 | context、URL、请求体 | JSON 响应、`APIError`、访问日志 | 是，可通过 `SetEnabled` 快速失败 |
| `UnionSigner` | 提供 ygg.Signer 接口，优先使用 hub 下发的纹理签名私钥，回退到本地 fallback | hub 私钥 PEM、版本号 | SHA1withRSA base64 值、活跃 key 指纹 | 是，`ModeDisabled` 拒绝一切签名 |
| `Verifier` | 校验 hub→member 消息签名、时间窗口、nonce 防重放 | 原始 body、三个专用请求头 | 成功或 403 语义错误 | 是，禁用时直接返回 disabled |
| `API` | 暴露 hub→member 受保护接口，并挂载 self-description、OAuth2 公钥文档 | Hooks、Verifier、Outbound、Signer、Grantor | HTTP handler 树 | 是，`Enabled()` 为 false 时返回 404 |
| `Grantor` | 构建 Union OAuth2 grant token，并暴露本站签名公钥 | uid、昵称、邮箱、hub RSA 公钥 | 加密 userInfoToken、重定向 URL | 是，仅当 `Enabled && UnionOAuth2` 生效 |
| `unionStack` | 启动期装配对象，并提供 `Enabled`、`gate`、`setMemberKey`、`setAPIRoot` 等热更新能力 | store、全局 config、fallback signer | 进程内活对象、审计入口 | 是，热开关控制全部 Union 行为 |

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L1-L200)
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L1-L120)
- [signer.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/signer.go#L1-L120)
- [verify.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go#L1-L120)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L1-L120)
- [oauth2grant.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/oauth2grant.go#L1-L120)
- [union_boot.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L1-L120)

## 系统架构总览

```mermaid
sequenceDiagram
    participant Player as "玩家"
    participant Local as "本地 SkinNexus"
    participant Hub as "Hub 主站"
    participant Store as "本地数据库"

    Player->>Local: 上传纹理或创建角色
    Local->>Store: 写入 uuid_map、players
    Local->>Local: UnionSigner.SignValue
    alt Hub 已下发纹理签名密钥
        Local-->>Player: 带 Union 签名的属性
    else 使用本地 fallback
        Local-->>Player: 带本地签名的属性
    end

    Note over Local,Hub: 同步阶段
    Local->>Hub: GET /serverlist + X-Union-Member-Key
    Hub-->>Local: {servers, version}
    Local->>Store: 缓存服务器列表

    Local->>Hub: GET /privatekey + X-Union-Member-Key
    Hub-->>Local: {privateKey, privateKeyVersion}
    Local->>Local: UnionSigner.SetKey
```

**图表来源**
- [outbound.go:120-240](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L120-L240)
- [signer.go:80-180](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/signer.go#L80-L180)
- [inbound.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L120-L200)
- [store_union.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/union.go#L1-L80)

## 详细组件分析

### Hub 与 Member 的角色边界

- **Hub**：拥有权威成员列表、纹理签名私钥、OAuth2 backend 加密公钥、黑名单数据。它向 member 推送列表、轮换纹理密钥、要求轮换 member_key。
- **Member**：运行 SkinNexus 实例，持有 `member_key`、本地纹理签名 fallback、用户与玩家映射，按 hub 指令同步列表、轮换密钥、处理 UUID remap，并向 hub 上报角色、绑定状态。

二者之间不是简单 REST 调用，而是“入站签名通道 + 出站认证通道”的组合：

- 入站：hub → member，必须携带签名头，由 Verifier 校验。
- 出站：member → hub，必须携带 `X-Union-Member-Key`，由 Outbound 统一附加。

**章节来源**
- [config.go:20-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L20-L80)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L1-120)
- [outbound.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L1-L80)

### 入站同步 inbound

`API` 负责把 hub→member 的请求交给具体处理器。受保护路径包括：

| 路径 | 方向 | 作用 | 安全要求 |
|---|---|---|---|
| `POST /api/union/member/updatelist` | hub→member | 拉取并缓存 hub 的成员站点列表 | 签名 + 时间窗口 + nonce |
| `POST /api/union/member/updateprivatekey` | hub→member | 安装 hub 下发的纹理签名私钥及版本 | 签名 + 时间窗口 + nonce |
| `POST /api/union/member/updatebackendkey` | hub→member | 轮换共享 member_key（默认禁用） | 签名 + 时间窗口 + nonce + 显式允许 |
| `POST /api/union/member/sync` | hub→member | 同步角色信息 | 签名 + 时间窗口 + nonce |
| `POST /api/union/member/remapuuid` | hub→member | 批量映射旧 UUID 到新 UUID | 签名 + 时间窗口 + nonce |
| `POST /api/union/member/diagnose` | hub→member | 连通性探测 | 签名 + 时间窗口 + nonce |
| `GET /api/union/member/queryemail` | hub→member | 按用户名查邮箱（可选 full/off） | 签名 + 时间窗口 + nonce |
| `POST /api/union/member/updateplugin` | hub→member | 固定拒绝：本站不支持远程安装插件（安全决策），返回 403 并落一条 `union.updateplugin.denied` 审计 | 签名 + 时间窗口 + nonce |
| `GET /api/union/member/$` | hub→member | 站点自描述，无需签名 | 无签名 |
| `GET /api/union/member/oauth2/$` | hub→member | 公开签名公钥文档 | 无签名，仅在 Grantor 可用时挂载 |

```mermaid
flowchart TD
    Start["收到 /api/union/member/*"] --> CheckEnabled{"API.Enabled()"}
    CheckEnabled -->|否| NotFound["返回 404"]
    CheckEnabled -->|是| IsProtected{"是否受保护路径"}
    IsProtected -->|是| VerifySig["Verifier.Middleware 验签"]
    VerifySig --> SigOk{"签名有效？"}
    SigOk -->|否| Forbidden["返回 403"]
    SigOk -->|是| Dispatch["分派到具体 handler"]
    IsProtected -->|否| Public["self-description 或 oauth2 公钥文档"]
    Dispatch --> End["写响应"]
    Public --> End
```

**图表来源**
- [inbound.go:60-140](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L60-L140)
- [verify.go:120-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go#L120-L220)

**章节来源**
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L1-L200)

### 出站广播 outbound

`Outbound` 是所有 member→hub 调用的中心。它负责：

- 在每次请求中添加 `X-Union-Member-Key`。
- 设置每个 hub 调用的超时。
- 解析 `/serverlist`、`/privatekey`、`/profile/bind`、`/profile/unmapped/byname/{name}`、`/oauth2/backend`、黑名单代理等响应。
- 将非 2xx 响应包装为 `APIError`。
- 记录 union_out 访问日志，供管理面板展示。

```mermaid
classDiagram
    class Outbound {
        -root string
        -client http.Client
        -key string
        -to time.Duration
        -enable bool
        -access accesslog.Logger
        +SetAccess(logger)
        +SetEnabled(on)
        +SetAPIRoot(root) error
        +SetMemberKey(key)
        +ServerList(ctx) ServerList
        +Privatekey(ctx) PrivateKeyDoc
        +OAuth2BackendKey(ctx) OAuth2BackendKey
        +Bind(ctx, uuid) BindToken
        +BindTo(ctx, uuid, token)
        +UnmappedByName(ctx, name) []UnmappedProfile
        +BlacklistQuery(ctx, params) ProxyResult
        +BlacklistCreate(ctx, body) ProxyResult
        +BlacklistInvalidate(ctx, id) ProxyResult
        +BlacklistDelete(ctx, id) ProxyResult
    }

    class ServerEntry {
        +string code
        +string name
        +string bs_root
    }

    class ServerList {
        +[]ServerEntry servers
        +string version
    }

    class PrivateKeyDoc {
        +string privateKey
        +string privateKeyVersion
    }

    Outbound --> ServerList : "解析"
    Outbound --> PrivateKeyDoc : "解析"
```

**图表来源**
- [outbound.go:1-240](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L1-L240)

**章节来源**
- [outbound.go:1-240](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L1-L240)

### OAuth2 grant

Union OAuth2 grant 令牌的构造顺序是协议冻结的：

1. 构造 `userInfo`：uid、nickname、email、expires_at。
2. 对 userInfo 的 base64 字符串计算 HMAC-SHA256，密钥是 `member_key`。
3. 用本地 `union_oauth2_sig_private_key` 对 `userInfo + "." + mac` 做 RSA-SHA256 PKCS#1 v1.5 签名。
4. 把 `{userInfo, mac, signature}` 序列化为 JSON。
5. 用 hub 的 RSA 公钥分段加密整个 JSON，最终 base64 作为 `userInfoToken`。
6. 重定向到 hub 的 continue 地址，且 `userInfoToken` 必须是第一个参数。

```mermaid
sequenceDiagram
    participant Client as "客户端浏览器"
    participant Member as "成员站"
    participant Hub as "Hub"

    Client->>Member: 登录并请求授权
    Member->>Hub: GET /oauth2/backend
    Hub-->>Member: {publicKey}
    Member->>Member: Grantor.GrantToken(uid, nickname, email, publicKey)
    Member-->>Client: 302 redirect?userInfoToken=...&original_query

    Note over Member,Hub: userInfoToken 包含 userInfo、HMAC、签名、加密后的 JSON
```

**图表来源**
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/oauth2grant.go#L1-L200)
- [outbound.go:240-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L240-L360)

**章节来源**
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/oauth2grant.go#L1-L200)

### 签名与验签 signer/verify

`UnionSigner` 实现 ygg.Signer，因此纹理签名路径不需要关心密钥来自 hub 还是本地：

- 如果当前有 hub 下发的私钥，则使用 hub 密钥签名。
- 否则委托给注入的 fallback signer。
- 如果既没有 hub 密钥也没有 fallback，返回 `ErrNoSigningKey`。
- 通过 `SetHubMode` 支持热切换：关闭时不使用 hub 密钥，即使 hub 密钥存在也只走本地 fallback。

`Verifier` 负责 hub→member 的消息验签：

- 读取 `X-Message-Signature`、`X-Message-Timestamp`、`X-Message-Nonce`。
- 先检查 nonce 是否重复。
- 再检查时间戳是否在 `[now-10s, now+30s]`。
- 然后拼接 `rawBody + timestamp + nonce`，用 hub 公钥做 RSA-SHA256 PKCS#1 v1.5 验证。
- 验签成功后才缓存 nonce。
- 支持两种 hub 公钥来源：固定 pinned PEM，或通过 `SetHostKeySource` 动态获取并短期缓存。

```mermaid
flowchart TD
    Start["Verifier.Verify(body, sig, ts, nonce)"] --> Headers{"三头是否存在"}
    Headers -->|否| HeaderErr["返回 header 缺失错误"]
    Headers -->|是| Replay{"nonce 是否已使用"}
    Replay -->|是| ReplayErr["返回重放攻击错误"]
    Replay -->|否| ParseTS["解析 Unix 秒时间戳"]
    ParseTS --> TSOK{"时间戳是否在窗口内"}
    TSOK -->|否| TimeErr["返回时间偏移错误"]
    TSOK -->|是| DecodeSig["base64 解码签名"]
    DecodeSig --> Key["解析 active hub 公钥"]
    Key --> Digest["SHA256(rawBody + ts + nonce)"]
    Digest --> RSA["RSA-SHA256 验签"]
    RSA --> Ok{"验签成功？"}
    Ok -->|否| SigErr["返回签名无效错误"]
    Ok -->|是| CacheNonce["缓存 nonce"]
    CacheNonce --> Success["返回成功"]
```

**图表来源**
- [verify.go:1-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go#L1-L220)

**章节来源**
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/signer.go#L1-L200)
- [verify.go:1-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go#L1-L220)

## 依赖关系分析

```mermaid
graph LR
    Boot["union_boot.go"] --> Stack["unionStack"]
    Stack --> Outbound["Outbound"]
    Stack --> Signer["UnionSigner"]
    Stack --> API["API"]
    Stack --> Grantor["Grantor"]

    API --> Verify["Verifier"]
    API --> Outbound
    API --> Signer
    API --> Grantor

    Admin["adminapi/union.go"] --> API
    Admin --> Signer
    Admin --> Outbound

    Web["webapi/webapi.go"] --> Outbound
    Web --> Store["store/union.go"]

    Inbound["inbound.go"] --> Store
```

**图表来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [adminapi_union.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go#L1-L120)
- [webapi.go:100-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webapi/webapi.go#L100-L200)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L1-L120)

**章节来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [adminapi_union.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go#L1-L120)
- [webapi.go:100-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webapi/webapi.go#L100-L200)

## 热开关机制与配置

### 热开关原理

`unionStack` 是 Union 模块的运行时容器：

- `on` 是原子布尔，表示模块是否启用。
- `gate(next)` 拦截所有 Union 路由，未启用时直接返回 404。
- `setEnabled` 同时更新：
  - `unionStack.on`
  - `Outbound.SetEnabled`
  - `UnionSigner.SetHubMode`
  - 开启时启动密钥轮换协程。
- `setAPIRoot`、`setMemberKey` 允许在不重启进程的情况下修改出站目标与共享密钥。

这意味着：**路由可以常驻，但每请求都会检查热开关**。关闭 Union 不等于卸载路由，而是让所有 Union 请求快速 404。

```mermaid
stateDiagram-v2
    [*] --> 关闭
    关闭 --> 启用 : setEnabled(true)
    启用 --> 关闭 : setEnabled(false)
    关闭 --> 关闭 : setMemberKey
    启用 --> 启用 : setAPIRoot
    启用 --> 启用 : setMemberKey
```

**图表来源**
- [union_boot.go:40-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L40-L120)

### 关键配置项

| 配置项 | 含义 | 默认行为 | 注意事项 |
|---|---|---|---|
| `Enabled` | 整个 Union 模块开关 | false | 关闭时构造函数仍返回 inert 对象 |
| `ApiRoot` | hub API 根地址 | 必填，启用时必须合法绝对 URL | 尾部斜杠会被裁剪 |
| `MemberKey` | 共享 member_key，用作出站认证和 OAuth2 HMAC 密钥 | 引导时可缺省，hub 可轮换 | 轮换后需持久化 |
| `HostPublicKeyPEM` | hub 消息签名公钥，固定 pin | 可为空，配合动态 key source | 解析失败会阻止启用 |
| `AllowUpdateBackendKey` | 是否允许 hub 通过 updatebackendkey 轮换 member_key | false | 安全设计：防止任意 signed 消息改写密钥 |
| `QueryEmailMode` | queryemail 行为 | `full`（`SKIN_UNION_QUERYEMAIL_MODE` 默认 full，空值也回退 full） | 只接受 full 或 off，其他视为关闭 |
| `HubOrigin` | CORS 允许的 hub origin | 从 ApiRoot 推导 | 显式配置优先 |
| `SigPrivateKeyPEM / SigPublicKeyPEM` | OAuth2 userinfo 签名密钥对 | 首次启动自动生成 RSA-4096 | 私有密钥不应泄露 |
| `YggdrasilApiVersion` | 成员站自描述中的 API 版本 | 由启动参数传入 | 用于兼容性报告 |
| `RequestTimeout` | 单个 hub 调用超时 | 5 秒 | 诊断逻辑可能用 10 秒 |

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L1-L200)
- [union_boot.go:120-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/union_boot.go#L120-L220)

## 典型使用场景

### 多站点共享纹理与玩家信息

1. member 启动后，UnionSigner 初始为本地 fallback。
2. hub 通过 `updateprivatekey` 下发纹理签名私钥及版本。
3. member 安装新密钥后，后续纹理签名使用 hub 密钥。
4. 管理员可通过管理面板查看当前签名模式：`disabled`、`local`、`union-managed`。
5. 新玩家注册或纹理上传后，webapi 异步调用 `SyncProfileCreate` 通知 hub。

```mermaid
sequenceDiagram
    participant Hub as "Hub"
    participant Member as "成员站"
    participant Admin as "管理员面板"

    Hub->>Member: POST updateprivatekey
    Member->>Member: UnionSigner.SetKey
    Admin->>Member: 查看签名模式
    Member-->>Admin: union-managed 或 local
    Member->>Hub: 异步同步新角色
```

**图表来源**
- [inbound.go:140-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L140-L200)
- [signer.go:120-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/signer.go#L120-L220)
- [webapi.go:160-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webapi/webapi.go#L160-L220)

### 新成员加入

1. hub 维护成员站点列表。
2. member 通过 `updatelist` 拉取最新 `servers` 数组，并缓存版本。
3. admin 面板提供“更新服务器列表”按钮，触发 `RefreshServerList`。
4. 列表变更会影响黑名单、成员可见性等上层逻辑。

**章节来源**
- [inbound.go:120-160](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L120-L160)
- [adminapi_union.go:80-160](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go#L80-L160)

### 同步失败重试

- `SyncProfileCreate` 是异步 best-effort 调用，失败会写入 audit 并打印日志。
- 管理面板的 diagnose 接口可探测 hub 连通性。
- 黑名单、角色同步等操作均记录审计行，便于定位失败原因。
- 对于 UUID remap，store 层采用排序遍历、逐条跳过冲突、提交前预检目标 UUID 占用，避免整批回滚导致部分正确映射丢失。

```mermaid
flowchart TD
    Start["Hub 下发 remap 批次"] --> Normalize["标准化 UUID"]
    Normalize --> Validate{"old/new 都是合法 UUID？"}
    Validate -->|否| Skip["跳过并计数"]
    Validate -->|是| CheckTarget["检查目标 UUID 是否已被占用"]
    CheckTarget --> Taken{"目标已占用？"}
    Taken -->|是| Skip
    Taken -->|否| Update["更新 uuid_map"]
    Update --> Applied["记录成功"]
    Skip --> Next["继续下一对"]
    Applied --> Next
    Next --> Commit{"事务提交成功？"}
    Commit -->|是| Done["返回 applied/skipped 计数"]
    Commit -->|否| Rollback["事务回滚并返回错误"]
```

**图表来源**
- [store_union.go:40-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/union.go#L40-L120)

**章节来源**
- [store_union.go:1-161](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/union.go#L1-L161)

## 常见问题排查

### member_key 不一致

**现象**
- hub 无法识别 member。
- outbound 调用返回 401/403。
- updatebackendkey 被拒绝。
- OAuth2 grant HMAC 校验失败。

**原因**
- 成员站配置的 `member_key` 与 hub 不同。
- hub 已通过 updatebackendkey 轮换密钥，但成员站未持久化。
- `AllowUpdateBackendKey` 未启用，禁止远程轮换。

**处理建议**
1. 确认 hub 上的 member_key 与成员站一致。
2. 若 hub 已轮换，确认成员站 `OnMemberKeyRotated` 回调已将新 key 写入 options。
3. 如需允许 hub 远程轮换，显式启用 `AllowUpdateBackendKey`，并评估安全风险。
4. 通过 admin 面板的“更新密钥对”或“自助诊断”观察 hub 连通状态。

**章节来源**
- [config.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L60-L120)
- [inbound.go:160-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/inbound.go#L160-L200)
- [oauth2grant.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/oauth2grant.go#L120-L200)

### 签名验签失败

**现象**
- hub→member 请求返回 403。
- 审计日志中出现签名无效、header 缺失、重放、时间偏移等错误。
- 纹理签名模式停留在 local 或 disabled。

**原因**
- `X-Message-Signature`、`X-Message-Timestamp`、`X-Message-Nonce` 缺失。
- 时间戳超出 `[now-10s, now+30s]`。
- nonce 被重复使用。
- hub 公钥未配置或动态获取失败。
- 签名算法或拼接顺序与协议不一致。

**处理建议**
1. 检查 hub 与成员站的系统时钟。
2. 确认 Verifier 已配置 pinned 公钥或动态 key source。
3. 检查 audit 日志中的具体失败原因。
4. 不要手动修改消息体、header 名称或拼接顺序。

**章节来源**
- [verify.go:1-220](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/verify.go#L1-L220)
- [config.go:20-80](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L20-L80)

### 网络超时

**现象**
- hub 不可达或响应慢。
- outbound 调用失败。
- diagnose 返回 upstream 错误。

**原因**
- hub 地址不可达。
- 防火墙阻断出站连接。
- 单请求超时默认 5 秒，长时间同步或 hub 负载高时容易超时。
- network timeout 属于 transport failure，不是业务错误码。

**处理建议**
1. 通过 admin 面板“自助诊断”测试 hub 连通性。
2. 检查出站网络策略、DNS、TLS。
3. 适当调整 `RequestTimeout`，但不要掩盖上游故障。
4. 关注 access log 中的 union_out outcome：ok、error、fail。

**章节来源**
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/outbound.go#L1-L120)
- [adminapi_union.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go#L120-L200)

### hub 不可达

**现象**
- updatelist 失败。
- updateprivatekey 失败。
- 成员列表不更新。
- 管理面板显示 upstream request failed。

**原因**
- hub 地址配置错误。
- hub 宕机或维护。
- TLS 证书或域名解析异常。
- Union 模块本身处于关闭状态，所有路由 404。

**处理建议**
1. 确认 `ApiRoot` 是合法的绝对 URL。
2. 确认 `Enabled` 已打开。
3. 使用 admin 面板的 diagnose 接口获取结构化诊断结果。
4. 检查 audit 与访问日志，区分“网络错误”和“hub 非 2xx”。

**章节来源**
- [config.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/union/config.go#L120-L200)
- [adminapi_union.go:100-180](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/adminapi/union.go#L100-L180)

## 结论

Union 联盟模块以“热开关 + 冻结契约 + 分层安全”为核心设计：

- 默认关闭，零网络暴露；启用后才装配 Outbound、Verifier、Signer、Grantor。
- hub→member 走签名通道，member→hub 走 member_key 认证通道。
- 纹理签名密钥可动态轮换，但签名算法、字段名、拼接顺序不得更改。
- OAuth2 grant 使用 member_key 做 HMAC、本地 RSA 私钥做签名、hub RSA 公钥做加密。
- UUID remap 和角色同步通过 store 层强约束，避免身份错乱。
- 运维层面通过 admin 面板提供密钥轮换、服务器列表刷新、角色同步和自助诊断。

部署时最关键的三件事是：确保 hub 与 member 的 member_key 一致、正确配置 hub 签名公钥或动态 key source、并在启用 Union 后验证 diagnose 和签名模式。
