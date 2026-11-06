# Union 联盟模块

**本文引用的文件**
- [config.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go)
- [inbound.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go)
- [outbound.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go)
- [signer.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go)
- [verify.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go)
- [oauth2grant.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go)
- [union_boot.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go)
- [union.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go)
- [store_union.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/union.go)

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件与职责边界](#核心组件与职责边界)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全特性](#性能与安全特性)
8. [典型使用场景](#典型使用场景)
9. [常见问题排查](#常见问题排查)
10. [结论](#结论)

## 引言

SkinNexus Union 联盟模块实现 MUA Union 的“成员站”侧能力：它既能接收来自 hub（联盟中心）的签名入站请求，也能向 hub 发起出站调用；同时负责纹理签名的分布式轮换、OAuth2 grant token 构建，以及站点间的纹理与玩家信息同步。

该模块遵循以下设计原则：

- **角色清晰**：hub 是权威数据源和调度者，member 是被管理节点；两者通过固定协议交互。
- **契约冻结**：成员列表、同步消息、签名格式不得随意变更。
- **默认关闭**：Union 默认关闭，路由返回 404，启用后才装配 Stack。
- **热开关**：`union_enabled` 控制是否处理 Union 请求；关闭时不主动连接 hub，也不信任 hub 密钥。
- **配置分层**：options 表优先，环境变量兜底，关键凭据支持运行时旋转。

## 项目结构

Union 相关代码主要分布在 `server/internal/union`，由 `server/cmd/skin-nexus/union_boot.go` 装配到运行期 Stack，并由 `server/internal/adminapi/union.go` 暴露管理端操作。

```mermaid
graph TB
    Boot["union_boot.go<br/>装配 unionStack"] --> Out["Outbound<br/>出站客户端"]
    Boot --> Signer["UnionSigner<br/>纹理签名轮换"]
    Boot --> API["API<br/>入站处理器"]
    Boot --> Grantor["Grantor<br/>OAuth2 grant 令牌"]
    API --> Verify["Verifier<br/>消息验签"]
    API --> StoreHooks["Store Hooks<br/>UUID 映射/玩家列表"]
    Admin["adminapi/union.go<br/>管理端路由"] --> Out
    Admin --> Signer
    Admin --> API
```

**图表来源**
- [union_boot.go:201-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L201-L360)
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L1-L120)
- [signer.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L1-L120)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L1-L120)
- [oauth2grant.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L1-L80)
- [verify.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L1-L80)
- [union.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go#L1-L60)

**章节来源**
- [union_boot.go:201-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L201-L360)
- [config.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go#L1-L80)

## 核心组件与职责边界

| 组件 | 职责 | 输入 | 输出/副作用 | 安全边界 |
|---|---|---|---|---|
| `Config` | Union 模块部署配置 | options、环境变量 | 校验结果、超时、Hub Origin | 默认关闭；非法值走 fail-closed |
| `Outbound` | member → hub 出站 HTTP 客户端 | 上下文、路径、JSON 体 | Hub JSON 响应或错误 | 每次请求携带 `X-Union-Member-Key`；带超时、响应大小上限 |
| `API` | hub → member 入站处理器 | HTTP 请求 | 业务回调、审计日志、200/403/404 | 除自描述和 OAuth2 key 外全部经签名验证 |
| `Verifier` | hub 消息验签中间件 | raw body + 三个签名头 | 403 或放行 | RSA-SHA256 + 时间窗 + nonce 防重放 |
| `UnionSigner` | 纹理签名密钥管理 | hub `/privatekey`、本地 fallback | SHA1withRSA 签名 | 可切换 hub/local；自动轮换 + 日预算熔断 |
| `Grantor` | Union OAuth2 grant token 构建 | 用户信息、hub RSA 公钥 | 加密 userInfoToken | HMAC-SHA256 + RSA 签名 + hub RSA 分块加密 |
| `unionStack` | 启动期装配与热开关门面 | options、store、fallback signer | Enabled / gate handler | 关闭时所有 Union 路由返回 404 |
| adminapi Union | 管理员对 Union 的操作入口 | 管理请求 | 状态、轮换、同步、黑名单代理 | 受 `Enabled()` 门控，失败写审计行 |

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go#L1-L200)
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L1-L120)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L1-L120)
- [verify.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L1-L80)
- [signer.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L1-L120)
- [oauth2grant.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L1-L80)
- [union_boot.go:20-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L20-L80)
- [union.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go#L1-L60)

## 架构总览

Union 的通信方向可以分成两条主线：

```mermaid
sequenceDiagram
    participant Hub as "Hub"
    participant Member as "Member 站点"
    participant Out as "Outbound"
    participant In as "API"
    participant V as "Verifier"
    participant S as "UnionSigner"
    participant G as "Grantor"

    Note over Hub,Member: 入站：hub → member
    Hub->>In: "POST /api/union/member/*"<br/>附带签名头
    In->>V: "验签(rawBody, timestamp, nonce)"
    V-->>In: "通过或 403"
    In->>Out: "拉取 serverlist/privatekey"
    Out-->>Hub: "GET /serverlist /privatekey"
    Hub-->>Out: "JSON 文档"
    Out-->>In: "ServerList/PrivateKeyDoc"
    In->>S: "SetKey(纹理私钥)"
    S-->>In: "指纹/版本"

    Note over Hub,Member: 出站：member → hub
    Member->>Out: "SyncProfileCreate/Sync/Bind/Diagnose..."
    Out->>Hub: "HTTP + X-Union-Member-Key"
    Hub-->>Out: "JSON 或错误"
    Out-->>Member: "结构化响应或 APIError"

    Note over Member,G: OAuth2 grant
    Member->>G: "GrantToken(uid, nickname, email, hubPublicKey)"
    G-->>Member: "userInfoToken"
```

**图表来源**
- [inbound.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L60-L120)
- [outbound.go:250-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L250-L420)
- [signer.go:250-444](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L250-L444)
- [oauth2grant.go:120-240](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L120-L240)
- [verify.go:201-260](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L201-L260)

## 详细组件分析

### hub/member 角色与 wire 契约冻结区

Union 协议将 hub 视为成员列表、纹理签名密钥、玩家绑定等权威方，member 提供本地玩家数据并遵守 hub 的调度指令。

冻结区包括：

- **成员列表字段**：`code`、`name`、`bs_root`。
- **服务器列表响应**：`{servers:[...], version}`。
- **私有纹理密钥响应**：`{privateKey, privateKeyVersion}`。
- **入站签名头**：`X-Message-Signature`、`X-Message-Timestamp`、`X-Message-Nonce`。
- **出站认证头**：`X-Union-Member-Key`。
- **同步消息**：`profileList:{uuid:name}`。
- **签名格式**：消息体拼接时间戳与随机数后做 RSA-SHA256。

这些名称、顺序和字节语义由包注释明确声明为互操作冻结；修改需要破坏性升级 hub 与所有 member。

```mermaid
flowchart TD
    Start(["Wire 契约"]) --> List["成员列表<br/>code/name/bs_root"]
    Start --> Sync["同步消息<br/>profileList"]
    Start --> Headers["签名头<br/>Signature/Timestamp/Nonce"]
    Start --> Auth["出站认证<br/>X-Union-Member-Key"]
    Start --> KeyDoc["纹理密钥文档<br/>privateKey/privateKeyVersion"]
    List --> Frozen["冻结：不得随意改名或重排"]
    Sync --> Frozen
    Headers --> Frozen
    Auth --> Frozen
    KeyDoc --> Frozen
```

**图表来源**
- [config.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go#L1-L80)
- [outbound.go:120-220](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L120-L220)

**章节来源**
- [config.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go#L1-L80)
- [outbound.go:120-220](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L120-L220)

### 入站同步 inbound

`API.Handler()` 注册 hub → member 的受保护路由：

| 路径 | 方法 | 行为 |
|---|---|---|
| `/api/union/member/updatelist` | POST | 拉取 hub serverlist，回调 `OnServerList` |
| `/api/union/member/updateprivatekey` | POST | 拉取 hub 私钥，更新 `UnionSigner` |
| `/api/union/member/updatebackendkey` | POST | 可选地旋转共享 member key |
| `/api/union/member/sync` | POST | 上传本地 `{uuid:name}` 列表 |
| `/api/union/member/remapuuid` | POST | 批量旧 UUID → 新 UUID 映射 |
| `/api/union/member/diagnose` | POST | 诊断通道 |
| `/api/union/member/queryemail` | GET | 按用户名查邮箱（取决于 `QueryEmailMode`） |
| `/api/union/member/updateplugin` | POST | 路由已注册但恒返回 403 并留审计（`remote_install_never_implemented`）：远程代码安装通道从未实现，这里是硬拦而不是空占位 |
| `/api/union/member/` | GET | 自描述，无需签名 |
| `/api/union/member/oauth2/` | GET | OAuth2 签名公钥文档，需启用 `UnionOAuth2` |

所有受保护端点都经过 `Verifier.Middleware`。未启用模块时，`Handler()` 直接返回 404 处理器。

```mermaid
flowchart TD
    Request["Hub 请求 /api/union/member/*"] --> Gate{"模块已启用？"}
    Gate -->|否| NotFound["返回 404"]
    Gate -->|是| Verify["Verifier 验签"]
    Verify --> Valid{"签名有效？"}
    Valid -->|否| Forbidden["返回 403 + 审计事件"]
    Valid -->|是| Route["分发到具体 handler"]
    Route --> UpdateList["updatelist → 拉取服务器列表"]
    Route --> UpdateKey["updateprivatekey → 设置纹理密钥"]
    Route --> UpdateKeyRot["updatebackendkey → 旋转成员密钥"]
    Route --> Sync["sync → 写入本地玩家列表"]
    Route --> Remap["remapuuid → 批量 UUID 重映射"]
```

**图表来源**
- [inbound.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L60-L200)
- [verify.go:201-260](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L201-L260)

**章节来源**
- [inbound.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L60-L200)

### 出站广播 outbound

`Outbound` 是 member → hub 的统一 HTTP 客户端。每个请求都会：

1. 检查模块是否启用。
2. 构造带超时的上下文。
3. 附加 `X-Union-Member-Key`。
4. 发送 JSON 请求。
5. 限制响应最大体积。
6. 记录访问日志。
7. 将非 2xx 包装为 `APIError`。

主要能力包括：

- 同步玩家创建、改名、删除。
- 全量同步 `profileList`。
- 拉取 hub serverlist 与 privatekey。
- 诊断连通性。
- 获取 OAuth2 backend public key。
- 绑定、解绑、UUID remap。
- 黑名单查询与代理。

```mermaid
flowchart TD
    Call["调用 Sync/Bind/ServerList/..."] --> Enabled{"Enabled()？"}
    Enabled -->|否| Disabled["返回 ErrDisabled"]
    Enabled -->|是| Build["构造请求<br/>apiRoot + path"]
    Build --> Timeout["context.WithTimeout"]
    Timeout --> Header["设置 X-Union-Member-Key"]
    Header --> Send["http.Client.Do"]
    Send --> Read["readCapped(maxResponseBytes)"]
    Read --> Status{"2xx？"}
    Status -->|否| APIError["封装 APIError"]
    Status -->|是| Decode["json.Unmarshal(out)"]
    APIError --> Log["logOut"]
    Decode --> Log
    Log --> Return["返回状态/原始体/错误"]
```

**图表来源**
- [outbound.go:420-625](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L420-L625)

**章节来源**
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L1-L120)
- [outbound.go:250-625](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L250-L625)

### OAuth2 grant

Union OAuth2 grant token 的构建流程严格遵循冻结顺序：

1. 构造 `userInfo`：`uid`、`nickname`、`email`、`expires_at = now + 600`。
2. 将 userInfo 序列化为 JSON 并 base64 编码。
3. 计算 MAC：`hex(HMAC-SHA256(member_key, userInfoBase64))`。
4. 对本机签名密钥做 RSA-SHA256：对 `userInfoBase64 + '.' + mac` 签名。
5. 生成明文 token 文档 `{userInfo, mac, signature}`。
6. 用 hub RSA 公钥做 PKCS#1 v1.5 分块加密，再整体 base64 编码。
7. 返回 `userInfoToken`，由 `GrantRedirectURL` 拼入继续 URL。

```mermaid
sequenceDiagram
    participant Local as "本地站点"
    participant Grantor as "Grantor"
    participant Hub as "Hub"

    Local->>Hub: "GET /oauth2/backend"
    Hub-->>Local: "{publicKey}"
    Local->>Grantor: "GrantToken(uid, nickname, email, publicKey)"
    Grantor->>Grantor: "编码 userInfoBase64"
    Grantor->>Grantor: "HMAC-SHA256(member_key, userInfoBase64)"
    Grantor->>Grantor: "RSA-SHA256(userInfoBase64 + '.' + mac)"
    Grantor->>Grantor: "Hub RSA 分块加密"
    Grantor-->>Local: "userInfoToken"
```

**图表来源**
- [oauth2grant.go:120-240](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L120-L240)
- [oauth2grant.go:240-304](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L240-L304)
- [outbound.go:380-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L380-L420)

**章节来源**
- [oauth2grant.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L1-L120)
- [oauth2grant.go:120-304](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L120-L304)

### 签名验签 signer/verify

#### Verifier：入站消息验签

Verifier 验证 hub → member 的请求：

- 要求三个签名头都存在。
- 先检查 nonce 是否重复。
- 解析 Unix 秒时间戳。
- 检查时间窗口：允许过去 10 秒、未来 30 秒。
- 拼接 `rawBody + timestamp + nonce`。
- 使用 hub RSA 公钥做 RSA-SHA256 验签。
- 验签成功后缓存 nonce，TTL 60 秒。

密钥来源支持两种模式：

- 固定 pinned PEM：构造函数传入，作为 fetch 失败的兜底。
- 动态 keySource：从 hub 根路径拉取签名公钥，短期缓存。

```mermaid
flowchart TD
    Input["rawBody + Signature + Timestamp + Nonce"] --> Headers{"三头齐全？"}
    Headers -->|否| HeaderErr["missing_header"]
    Headers -->|是| Replay{"nonce 已出现？"}
    Replay -->|是| ReplayErr["replayed_nonce"]
    Replay -->|否| Time["解析时间戳"]
    Time --> Window{"在 [-10s, +30s]？"}
    Window -->|否| Skew["timestamp_out_of_window"]
    Window -->|Valid| Payload["拼接 rawBody + timestamp + nonce"]
    Payload --> Base64["base64 解码签名"]
    Base64 --> Key["解析 activeKey"]
    Key --> RSA["RSA-SHA256 验签"]
    RSA --> Success["成功 → 缓存 nonce"]
    HeaderErr --> Fail["403 + 审计"]
    ReplayErr --> Fail
    Skew --> Fail
    Fail
```

**图表来源**
- [verify.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L1-L120)
- [verify.go:201-381](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L201-L381)

#### UnionSigner：纹理签名轮换

`UnionSigner` 是 yggdrasil 纹理签名接口实现，支持双密钥源：

- `local`：本地 fallback signer。
- `union-managed`：hub 下发的纹理私钥。
- `disabled`：模块关闭。

轮换策略：

- 每 10~15 分钟加抖动轮询 `/privatekey`。
- 仅当指纹变化时切换。
- 同一天超过 3 次变更则暂停自动轮换。
- 可通过管理端恢复轮换或强制一次轮换。
- 每次落地密钥会持久化，重启后先恢复 hub 密钥，避免重启期间退回本地密钥。

```mermaid
stateDiagram-v2
    [*] --> 禁用
    禁用 --> 本地 : "Enabled=true 且无 hub 密钥"
    本地 --> 联盟托管 : "指纹变化"
    联盟托管 --> 本地 : "SetHubMode(false)"
    联盟托管 --> 联盟托管 : "指纹不变"
    本地 --> 本地 : "fallback 签名"
    联盟托管 --> 联盟托管 : "hub 密钥签名"
    联盟托管 --> 暂停 : "当日变更超过 3 次"
    暂停 --> 联盟托管 : "ResumeRotation"
```

**图表来源**
- [signer.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L1-L120)
- [signer.go:250-444](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L250-L444)

**章节来源**
- [verify.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L1-L120)
- [verify.go:201-381](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L201-L381)
- [signer.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L1-L120)
- [signer.go:250-444](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L250-L444)

### 热开关机制

Union 的热开关由 `unionStack` 和多个组件的 `Enabled()`/`SetEnabled()` 共同实现：

- `union_enabled` 为 false 时：
  - 公共路由常驻，但被 `gate` 拦截返回 404。
  - `Outbound` 所有调用返回 `ErrDisabled`。
  - `UnionSigner` 不再使用 hub 密钥，只走本地 fallback。
  - `Verifier` 中间件返回 404。
  - OAuth2 key 端点在模块关闭时返回 404，仅在功能关闭时返回 403。
- 开启后：
  - 启动 `StartRotation`。
  - 出站请求真正发往 hub。
  - 纹理签名可使用 hub 密钥。

```mermaid
flowchart TD
    Toggle["设置 union_enabled"] --> On{"on == true？"}
    On -->|否| Off["out.SetEnabled(false)<br/>signer.SetHubMode(false)"]
    On -->|是| StartLoop["signer.StartRotation(ctx, 12min)"]
    Off --> Disabled["模块零表面：404/ErrDisabled"]
    StartLoop --> Live["Hub 密钥轮换生效"]
```

**图表来源**
- [union_boot.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L60-L120)
- [outbound.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L120-L200)
- [signer.go:80-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L80-L120)
- [verify.go:201-240](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L201-L240)
- [oauth2grant.go:260-304](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L260-L304)

**章节来源**
- [union_boot.go:20-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L20-L120)

### hub 配置项说明

| 配置项 | 含义 | 默认值/约束 |
|---|---|---|
| `union_enabled` | 是否启用 Union 模块 | false；关闭时路由 404 |
| `union_api_root` | hub API 根地址 | 回退到 blessed 默认值 |
| `union_member_key` | hub-member 共享密钥 | 启动时可缺省，可由 hub 旋转 |
| `union_enable_update` | 是否允许 hub 远端旋转 member key | false |
| `union_enable_oauth2` | 是否启用 Union OAuth2 | true |
| `union_queryemail_mode` | 邮箱查询模式 | 默认 `full` |
| `union_host_public_key_path` | hub 签名公钥 pinned PEM 文件 | 可选，仅作为 keySource 失败兜底 |
| `union_oauth2_sig_private_key/public_key` | 本站 OAuth2 用户信息签名密钥对 | 首次自动生成 RSA-4096 |

**章节来源**
- [config.go:80-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go#L80-L200)
- [union_boot.go:201-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L201-L360)

## 依赖关系分析

```mermaid
graph LR
    Config["union.Config"] --> Outbound["union.Outbound"]
    Config --> API["union.API"]
    Config --> Signer["union.UnionSigner"]
    Config --> Grantor["union.Grantor"]
    API --> Verifier["union.Verifier"]
    API --> Outbound
    API --> Signer
    API --> Grantor
    Boot["cmd/union_boot"] --> Config
    Boot --> Outbound
    Boot --> Signer
    Boot --> API
    Boot --> Grantor
    Admin["adminapi/union"] --> Outbound
    Admin --> Signer
    Admin --> API
    Store["store.union"] --> API
```

**图表来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/config.go#L1-L200)
- [outbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L1-L120)
- [inbound.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L1-L120)
- [signer.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L1-L120)
- [oauth2grant.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L1-L80)
- [union_boot.go:201-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L201-L360)
- [union.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go#L1-L60)
- [store_union.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/union.go#L1-L60)

耦合关系要点：

- `union` 包内部保持低耦合：`API` 通过 `Hooks` 访问 store，避免直接引入 `internal/store`。
- `unionStack` 是唯一承担装配逻辑的地方，便于测试和热切换。
- adminapi 不实现 Union 协议，只做现有能力的编排。
- store 层专注 SQL 查询和 UUID 一致性保护。

**章节来源**
- [union_boot.go:201-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L201-L360)
- [inbound.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L1-L60)
- [store_union.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/union.go#L1-L60)

## 性能与安全特性

### 性能

- 出站请求默认 5 秒超时，诊断通道使用 10 秒。
- 响应体最多缓冲 8MB，防止 hub 持续流式传输耗尽内存。
- `Outbound` 对每次 hub 调用记录 outcome、method、path、status、耗时。
- `Verifier` 的 nonce 缓存采用懒清理，超过一半 TTL 或条目超过 256 时扫描。
- `UnionSigner` 轮换间隔落在 10~15 分钟，并加入最多 90 秒抖动。
- hub 签名公钥动态来源有 5 分钟缓存，避免频繁读取 hub 根路径。

### 安全

- 入站消息使用 RSA-SHA256 签名，禁止重放，严格时间窗。
- hub 签名公钥支持 pinned PEM 与动态 keySource 双轨。
- member key 旋转默认关闭远端能力，必须显式开启 `AllowUpdateBackendKey`。
- OAuth2 grant token 使用 HMAC + RSA 签名 + hub RSA 分块加密。
- UUID 重映射对目标 uuid 冲突进行硬保护，拒绝盲覆盖。
- 所有安全事件通过 `AuditFunc` 输出，并落审计库。

**章节来源**
- [outbound.go:420-625](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L420-L625)
- [verify.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L1-L120)
- [signer.go:250-444](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L250-L444)
- [oauth2grant.go:120-240](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/oauth2grant.go#L120-L240)
- [store_union.go:60-161](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/union.go#L60-L161)

## 典型使用场景

### 多站点共享纹理与玩家信息

多站点组成 Union 后：

1. member 启动后通过 `updatelist` 获取其他站点列表。
2. hub 推送 `/privatekey`，member 使用 `UnionSigner` 签发纹理属性。
3. member 通过 `/sync` 上报本地 `{uuid:name}` 列表。
4. 纹理域名从 hub serverlist 的 `bs_root` 提取并写入皮肤白名单。

```mermaid
sequenceDiagram
    participant Hub as "Hub"
    participant A as "站点 A"
    participant B as "站点 B"

    Hub->>A: "updatelist"
    Hub->>B: "updatelist"
    Hub->>A: "updateprivatekey"
    Hub->>B: "updateprivatekey"
    A->>Hub: "sync {uuid:name}"
    B->>Hub: "sync {uuid:name}"
    Hub-->>A: "接受"
    Hub-->>B: "接受"
```

**图表来源**
- [inbound.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L120-L200)
- [outbound.go:300-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L300-L360)
- [union_boot.go:260-320](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L260-L320)

**章节来源**
- [inbound.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L120-L200)
- [outbound.go:300-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L300-L360)
- [union_boot.go:260-320](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L260-L320)

### 新成员加入

典型流程：

1. hub 向 member 发送 `updatelist`，member 写入本地 server list 版本。
2. hub 向 member 发送 `updateprivatekey`，member 更新纹理签名密钥。
3. member 通过 `updatebackendkey` 同步新的共享 member key（需显式允许）。
4. member 启动 `StartRotation`，后续定期轮询 hub 私钥。

**章节来源**
- [inbound.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L120-L200)
- [signer.go:250-444](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L250-L444)
- [union_boot.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L60-L120)

### 同步失败重试

member 应基于以下信号判断是否重试：

- `Outbound` 返回 `ErrDisabled`：不是网络问题，而是模块关闭。
- `APIError.StatusCode >= 400`：hub 已应答，但业务失败。
- 上下文超时：可能是网络延迟或 hub 不可达。
- 诊断通道返回 `status:error`：可直接展示 hub 的非 2xx 响应。

建议重试策略：

- 临时网络错误：指数退避重试。
- 403/401：检查 member key 或签名配置，不应无限重试。
- 429：按 Retry-After 或固定间隔重试。
- 5xx：短暂重试后告警。

**章节来源**
- [outbound.go:420-625](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L420-L625)

## 常见问题排查

### member_key 不一致

**现象**：出站请求被 hub 拒绝，或 `updatebackendkey` 无法生效。

**可能原因**：

- 本端 `union_member_key` 与 hub 记录不一致。
- hub 通过 `updatebackendkey` 更新了 member key，但本地未持久化。
- 启用了 `AllowUpdateBackendKey`，但实际配置未同步。

**处理步骤**：

1. 确认 hub 当前 member key 与本端选项一致。
2. 如果允许远端旋转，确保 `union_enable_update` 正确。
3. 检查 `OnMemberKeyRotated` 回调是否成功写入 options。
4. 通过 admin 诊断接口观察出站状态。

**章节来源**
- [inbound.go:160-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/inbound.go#L160-L200)
- [union_boot.go:260-320](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L260-L320)

### 签名验签失败

**现象**：hub 入站请求收到 403，审计中出现 `invalid_signature`、`missing_header`、`replayed_nonce` 或 `timestamp_out_of_window`。

**可能原因**：

- 缺少 `X-Message-Signature`、`X-Message-Timestamp`、`X-Message-Nonce`。
- hub 与 member 系统时钟偏差超出 ±10s/+30s。
- hub 签名公钥无法从 keySource 获取，且没有 pinned PEM。
- hub 密钥已轮换，但 member 尚未拉取 `/privatekey`。

**处理步骤**：

1. 检查请求是否携带三个签名头。
2. 校准服务器时钟。
3. 确认 `HostPublicKeyPEM` 或 keySource 可用。
4. 触发一次 `updateprivatekey` 或 `ForceRotation`。

**章节来源**
- [verify.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L1-L120)
- [verify.go:201-381](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/verify.go#L201-L381)
- [signer.go:250-444](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/signer.go#L250-L444)

### 网络超时

**现象**：`Diagnose` 返回 exception，或出站调用报 context deadline exceeded。

**可能原因**：

- hub 不可达。
- DNS 解析缓慢。
- TLS 握手超时。
- 自定义 `RequestTimeout` 过短。

**处理步骤**：

1. 使用 admin 诊断端点查看 hub 连通性。
2. 检查 hub API root 是否为绝对 URL。
3. 确认出站访问日志中 latency 与 status。
4. 如需诊断，可适当增大超时，但不要长期放宽。

**章节来源**
- [outbound.go:360-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L360-L420)
- [outbound.go:420-625](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/union/outbound.go#L420-L625)

### hub 不可达

**现象**：serverlist、privatekey、diagnose 均失败；纹理签名回落到本地 fallback。

**可能原因**：

- hub 下线或防火墙阻断。
- `union_api_root` 配置错误。
- 模块处于 disabled 状态，根本不会发起出站请求。

**处理步骤**：

1. 确认 `union_enabled` 为 true。
2. 检查 `union_api_root` 是否为合法绝对 URL。
3. 通过 admin 面板执行“更新服务器列表”和“更新密钥对”。
4. 查看审计事件中的上游错误。

**章节来源**
- [union_boot.go:201-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/union_boot.go#L201-L360)
- [union.go:60-160](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go#L60-L160)

## 结论

Union 联盟模块是一个以 hub 为中心、member 为执行端的跨站点协作子系统。它通过冻结的 wire 契约保证多站点互通，通过热开关保证默认零攻击面，通过签名、nonce、时间窗、member key 轮换和 UUID 重映射保护提升安全性。

部署时应重点关注：

- 初始阶段保持 `union_enabled=false`，确认 hub 可达后再开启。
- 不要随意修改成员列表、同步消息和签名格式。
- 妥善维护 `member_key`、hub 签名公钥和本地 OAuth2 签名密钥对。
- 将诊断和审计纳入监控，以便快速区分网络问题、配置问题和 hub 侧异常。
- 在大规模联盟中，把 hub 密钥轮换、serverlist 版本和纹理域名白名单纳入发布流程。
