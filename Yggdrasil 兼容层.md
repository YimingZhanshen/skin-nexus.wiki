# Yggdrasil 兼容层

**本文引用的文件**
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go)
- [http.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go)
- [signer.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/signer.go)
- [models.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/models.go)
- [fallback.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go)
- [clientip_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/clientip_test.go)
- [ttl_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/ttl_test.go)
- [accesslog_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/accesslog_test.go)
- [limiter.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ratelimit/limiter.go)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与容量特性](#性能与容量特性)
8. [调试与故障排查](#调试与故障排查)
9. [契约冻结区与兼容性约束](#契约冻结区与兼容性约束)
10. [结论](#结论)

## 简介
SkinNexus 的 Yggdrasil 兼容层是 Minecraft 外置登录适配器，把 SkinNexus 的用户、玩家、令牌与会话能力暴露为标准的 Yggdrasil API。部署方只需让 authlib-injector 指向 `https://你的域名/api/yggdrasil`，客户端和服务器端插件无需修改即可接入。

该兼容层提供三类能力：
- 认证与会话：authenticate、refresh、validate、invalidate、signout；joinServer、hasJoined、profile。
- 纹理签名：LocalSigner 生成 textures 属性的 Base64 + SHA1withRSA 签名，并通过 metadata 暴露公钥。
- 兼容兜底：当本地无法找到玩家或会话时，可选择向 Mojang 官方 sessionserver 发起 fallback 请求，避免正式账户被踢出。

## 项目结构
Yggdrasil 兼容层位于 Go 模块 `server/internal/ygg`，由 HTTP 路由层、业务 Service、纹理签名器、Mojang fallback、数据模型以及一系列契约测试组成。外部通过 `/api/yggdrasil/**` 路由挂载到 `API.Handler()`。

```mermaid
graph TB
    Client["Minecraft 客户端<br/>或 authlib-injector"] --> ALI["authlib-injector<br/>发现 /api/yggdrasil"]
    ALI --> Router["HTTP 路由层<br/>API.Handler()"]
    Router --> Service["ygg.Service<br/>认证/会话/TTL/限流"]
    Service --> Store["存储接口<br/>用户/玩家/令牌/Join"]
    Service --> Signer["Signer 接口<br/>LocalSigner"]
    Router --> Fallback["Fallback<br/>Mojang sessionserver"]
    Router --> AccessLog["访问日志<br/>accesslog.Logger"]
```

**图表来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L120)
- [signer.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/signer.go#L1-L60)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L1-L60)

**章节来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L120)

## 核心组件
- **API（HTTP 路由层）**：注册 `/api/yggdrasil/{authserver,sessionserver,api}` 下的所有端点，负责内容类型校验、元数据响应、CORS、ALI 头、客户端 IP、UA 写入访问日志。
- **Service（业务层）**：实现 authenticate、refresh、validate、invalidate、signout、join、hasJoined、profile、bulk profile lookup，并处理双 TTL 窗口、same-username gap、token 上限、搜索上限等兼容语义。
- **Signer（纹理签名接口）**：对外暴露 `SignValue`、`PublicKeyPEM`、`KeyFingerprint`；默认实现为 `LocalSigner`。
- **LocalSigner（本地签名器）**：加载或生成 RSA 私钥，对 textures 值做 SHA1withRSA 签名，并向 metadata 返回 X.509 SubjectPublicKeyInfo PEM。
- **Fallback（Mojang 兜底）**：在 profile 与 hasJoined 本地 MISS 时，可选地向 `https://sessionserver.mojang.com` 发起受限请求，失败则回退到空响应。
- **Model（数据模型）**：定义 Profile、Property、texturesJSON、TextureSet 等 DTO，保证 textures 为空时序列化 `{}` 而非 null。

**章节来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L120)
- [service.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L200)
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/signer.go#L1-L108)
- [models.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/models.go#L1-L105)
- [fallback.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L1-L120)

## 架构总览
请求链路按“先本地、后兜底”的顺序执行：

```mermaid
sequenceDiagram
    participant C as "客户端"
    participant R as "API 路由层"
    participant L as "ratelimit.Limiter"
    participant S as "ygg.Service"
    participant ST as "Store(用户/玩家/令牌)"
    participant T as "texture.Store"
    participant M as "Mojang Fallback"

    C->>R: POST /api/yggdrasil/authserver/authenticate
    R->>L: Allow(IP)
    alt 超出速率限制
        L-->>R: 拒绝
        R-->>C: 429/403
    else 允许
        R->>S: Authenticate(用户名/密码)
        S->>ST: 查用户/校验密码
        ST-->>S: User/错误
        S->>T: 组装 textures 属性
        T-->>S: Property[]
        S-->>R: Token/Player
        R-->>C: 200 JSON
    end

    C->>R: GET /api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}
    R->>S: Profile(uuid)
    S->>ST: player_brief
    ST-->>S: Player?
    alt 本地命中
        S-->>R: Profile + textures
        R-->>C: 200 JSON
    else 本地未命中
        R->>M: profile(uuid)
        alt Mojang 成功
            M-->>R: 原始 JSON
            R-->>C: 200 JSON
        else Mojang 失败
            M-->>R: 不触发
            R-->>C: 204
        end
    end
```

**图表来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L60-L120)
- [service.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L200)
- [fallback.go:60-160](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L60-L160)

## 详细组件分析

### HTTP 路由与端点
`API.Handler()` 注册以下端点：
- `GET /api/yggdrasil/`：metadata，包含 serverName、implementationName、implementationVersion、links、skinDomains、signaturePublickey、feature.non_email_login，以及可选的 OIDC discovery feature。
- `POST /api/yggdrasil/authserver/authenticate`：登录，返回 access_token、client_token、selected_profile、expires_at 等字段。
- `POST /api/yggdrasil/authserver/refresh`：刷新 token，受双 TTL 窗口控制。
- `POST /api/yggdrasil/authserver/validate`：校验 access_token + client_token。
- `POST /api/yggdrasil/authserver/invalidate`：使令失效。
- `POST /api/yggdrasil/authserver/signout`：登出。
- `POST /api/yggdrasil/sessionserver/session/minecraft/join`：加入服务器。
- `GET /api/yggdrasil/sessionserver/session/minecraft/hasJoined`：验证是否已加入。
- `GET /api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}`：获取玩家资料。
- `POST /api/yggdrasil/api/profiles/minecraft`：批量查询玩家资料。
- `GET /api/yggdrasil/api/users/profiles/minecraft/{name}`：按名称查询。

鉴权行为：
- 非 JSON POST 返回 200 + error 体，保持 yggdrasil-connect 语义。
- 未知资源使用 204 No Content，而不是 404/4xx。
- authenticate/refresh 可接入 `ratelimit.Limiter`，防止凭证猜测。
- authenticate 还受 same-username gap 保护，同一用户名两次调用之间需间隔配置毫秒数。

客户端 IP 行为：
- 可信代理下取 XFF 最后一个 IP；直连公网时丢弃伪造 XFF。
- IPv4 去除端口，IPv6 保留方括号形式。
- UA 与 IP 会写入访问日志，但不会改变业务响应。

**章节来源**
- [http.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L200)
- [clientip_test.go:1-79](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/clientip_test.go#L1-L79)

### Service：认证、会话与 TTL
Service 封装了 Yggdrasil 的核心状态机：
- 错误映射：invalid credentials、invalid token、profile not found、session not found、email unverified、player mismatch 对应 legacy 语义。
- Store 接口：User、Player、Token、JoinSession 的读写。
- 双 TTL 窗口：
  - `<3天`：validate/join/refresh 均通过。
  - `3–7天`：validate/join 拒绝，refresh 仍可发放替换 token。
  - `>7天`：全部拒绝，必须重新登录。
- refresh 新 token 的软过期从“当前时间”开始计算，而不是沿用旧 token issue 时间。
- 被 invalidate 的 token 始终死亡。
- CreatedAt 为零且已软过期时，refresh 关闭失败。
- 可通过 `SetTokenWindowsResolver` 注入运行时窗口。
- same-username gap：基于用户名滑动窗口，共享 NAT 不影响不同用户名。
- token 上限：全局并发 token 数量上限。
- 搜索上限：批量 profile 查询最多返回固定匹配数，超过直接拒绝，不做截断。

```mermaid
flowchart TD
    Start(["进入 Validate/Refresh"]) --> CheckInvalid["检查 Invalidate"]
    CheckInvalid -->|已失效| Dead["直接拒绝"]
    CheckInvalid -->|未失效| CheckCreated["检查 CreatedAt"]
    CheckCreated -->|为零且已过软窗口| Closed["关闭失败"]
    CheckCreated -->|有效| Windows["读取双 TTL 窗口"]
    Windows --> Age{"年龄判断"}
    Age -->|< 软窗口| Pass["通过"]
    Age -->|软窗口内但硬窗口外| SoftReject["validate/join 拒绝<br/>refresh 可换发"]
    Age -->|> 硬窗口| HardDead["完全失效"]
```

**图表来源**
- [service.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L200)
- [ttl_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/ttl_test.go#L1-L200)

**章节来源**
- [service.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L200)
- [ttl_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/ttl_test.go#L1-L200)

### LocalSigner：纹理签名
LocalSigner 的职责：
- 从 PKCS#8 PEM 路径加载私钥；若不存在则生成 4096 位 RSA 私钥并以 0600 权限持久化。
- 对 textures 值的 Base64 字符串进行 SHA1withRSA 签名。
- 暴露 SubjectPublicKeyInfo 格式的公钥 PEM，供 metadata 的 signaturePublickey 使用。
- 生成公钥指纹 SHA256 前缀，用于管理界面与审计。

```mermaid
classDiagram
    class Signer {
        +SignValue(value string) string
        +PublicKeyPEM() string
        +KeyFingerprint() string
    }
    class LocalSigner {
        -key *rsa.PrivateKey
        -publicPEM string
        -fp string
        +NewLocalSigner(path string) LocalSigner
        +SignValue(value string) string
        +PublicKeyPEM() string
        +KeyFingerprint() string
    }
    Signer <|.. LocalSigner : "实现"
```

**图表来源**
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/signer.go#L1-L108)

**章节来源**
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/signer.go#L1-L108)

### Models：Textures 序列化契约
Models 保证：
- textures 属性为空时必须序列化为 `{}`，不能是 null 或数组。
- timestamp 单位为毫秒。
- UUID 为 32 位小写十六进制，不含连字符。
- AssembleTextures 根据 SkinURL、SkinModel、CapeURL 构造 textures JSON，并在需要时附加 signature。
- 同时追加 uploadableTextures 属性，值为 `skin,cape`，与上游一致。

**章节来源**
- [models.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/models.go#L1-L105)

### Fallback：Mojang 兜底策略
Fallback 仅对 profile 与 hasJoined 生效，且仅在本地 MISS 时尝试：
- 基础 URL 固定为 `https://sessionserver.mojang.com`。
- 最大响应体 1 MiB。
- 超时 4 秒。
- 禁止跟随重定向。
- 出站 dialer 只允许全局单播地址，拒绝环回、RFC1918、CGNAT、链路本地、 unspecified。
- 响应必须先解析为包含 id 与 name 的 JSON 对象，否则视为失败。
- hasJoined 仅转发合法 ASCII Minecraft 用户名、serverId 与可解析 IP。
- 所有失败都折叠为“不触发 fallback”，即继续走 204 空响应。

```mermaid
flowchart TD
    Enter(["本地 MISS"]) --> Enabled{"Fallback 启用?"}
    Enabled -->|否| Miss["返回 204"]
    Enabled -->|是| ProfileOrJoin{"profile 还是 hasJoined?"}
    ProfileOrJoin --> Profile["profile(uuid)"]
    ProfileOrJoin --> Join["hasJoined(username, serverId, ip)"]
    Profile --> ValidateUUID["校验 32 位小写十六进制"]
    Join --> ValidateName["校验 Mojang 用户名字符集"]
    ValidateUUID -->|非法| Miss
    ValidateName -->|非法| Miss
    ValidateUUID --> Fetch["受限 HTTP 请求"]
    ValidateName --> Fetch
    Fetch --> BodyCheck{"200 + <1MiB + JSON(id,name)?"}
    BodyCheck -->|是| Passthrough["透传原始 JSON"]
    BodyCheck -->|否| Miss
```

**图表来源**
- [fallback.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L1-L200)

**章节来源**
- [fallback.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L1-L200)
- [fallback_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback_test.go#L1-L200)

### 访问日志集成
API 层将 authenticate、refresh、validate、join、hasJoined、profile 等请求记录到 accesslog：
- 记录 kind、outcome、who、detail、IP、UA。
- 未安装 logger 时行为完全 nil-safe，不影响任何 wire 响应。
- 400 解析失败的 authenticate 请求不产生流量行。
- 已知场景如 profile miss、local hit、hasJoined miss、authenticate fail、join invalid_token 都有契约测试覆盖。

**章节来源**
- [accesslog_test.go:1-127](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/accesslog_test.go#L1-L127)
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L120)

## 依赖关系分析

```mermaid
graph LR
    API["API(http.go)"] --> Service["Service(service.go)"]
    API --> Fallback["Fallback(fallback.go)"]
    API --> AccessLog["accesslog.Logger"]
    Service --> Store["Store 接口"]
    Service --> Signer["Signer 接口"]
    Signer --> LocalSigner["LocalSigner(signer.go)"]
    API --> RateLimit["ratelimit.Limiter(limiter.go)"]
    Service --> Model["models.go"]
```

**图表来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L120)
- [service.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L200)
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/signer.go#L1-L108)
- [models.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/models.go#L1-L105)
- [fallback.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L1-L120)
- [limiter.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ratelimit/limiter.go#L1-L120)

耦合与内聚特征：
- HTTP 层只关心协议边界、路由、内容类型、CORS、ALI 头、日志与 fallback 开关。
- Service 集中处理认证、会话、TTL、限流门控与文本纹理组装。
- Signer 与 Store 是抽象接口，便于 phase 2 引入 UnionSigner 和真实数据库实现。
- Fallback 独立于业务逻辑，只在特定 MISS 路径被调用。
- ratelimit 包提供进程内滑动窗口与失败锁死，无外部依赖。

潜在循环依赖：
- 当前结构以单向依赖为主，未见明显循环导入；Service 依赖 Signer 与 Store 接口，HTTP 层依赖 Service、Fallback 与 Logger。

**章节来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L1-L120)
- [service.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/service.go#L1-L200)
- [limiter.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ratelimit/limiter.go#L1-L120)

## 性能与容量特性
- 本地 profile 查询优先命中 store.player_brief，避免额外网络开销。
- textures 属性在内存中组装，按需签名；未签名请求跳过 RSA 运算。
- Fallback 请求有 4 秒硬超时、1 MiB 体大小限制、禁止重定向、只拨号公网地址，避免雪崩与 SSRF。
- ratelimit 使用内存映射加后台清扫，支持滑动窗口与失败锁定，适合单机部署。
- same-username gap 只按用户名隔离，不惩罚共享 NAT 下的其他用户。
- 批量 profile 查询有上限，超过上限直接拒绝，避免大集合放大。

[本节为通用性能说明，不直接分析具体代码片段]

## 调试与故障排查

### 常用 curl 示例
- 查看 metadata：
  ```bash
  curl -s https://你的域名/api/yggdrasil/ | jq .
  ```
- 测试 authenticate：
  ```bash
  curl -s -X POST https://你的域名/api/yggdrasil/authserver/authenticate \
    -H "Content-Type: application/json" \
    -d '{"username":"steve","password":"pw-ok","clientToken":"ct-1"}'
  ```
- 查询玩家资料：
  ```bash
  curl -s "https://你的域名/api/yggdrasil/sessionserver/session/minecraft/profile/069a79f444e94726a5befca90e38aaf5"
  ```
- 验证 join：
  ```bash
  curl -s "https://你的域名/api/yggdrasil/sessionserver/session/minecraft/hasJoined?username=Steve&serverId=srv-1"
  ```
- 批量查询：
  ```bash
  curl -s -X POST https://你的域名/api/yggdrasil/api/profiles/minecraft \
    -H "Content-Type: application/json" \
    -d '["Steve","Notch"]'
  ```

### 日志查看
- 若启用了访问日志，重点观察 ygg 相关条目中的 kind、outcome、who、detail、IP、UA。
- authenticate 失败应出现 invalid_credentials，且 who 为尝试登录的用户名。
- join 失败可能显示 invalid_token，并附带 serverId。
- profile miss 应为 OutcomeMiss 且 detail 包含 src=none；local hit 为 OutcomeOK 且 src=local。

### Fallback 失败排查
- 确认面板开关 `ygg_mojang_fallback` 已启用。
- 检查是否为本地玩家：本地命中不会触发 fallback。
- 检查 UUID 是否为 32 位小写十六进制；含连字符会被规范化，但仍需合法 hex。
- 检查 Mojang 是否可达：fallback 禁用重定向、只接受 200 + JSON(id,name)。
- 若返回 204，可能是本地 MISS 且 fallback 未成功，也可能是请求参数被提前拒绝。
- 关注 captive portal、HTML 响应、4xx/5xx、超大响应体，这些都会导致 fallback 静默失败。

**章节来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http.go#L60-L120)
- [accesslog_test.go:1-127](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/accesslog_test.go#L1-L127)
- [fallback.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback.go#L60-L200)

## 契约冻结区与兼容性约束
本兼容层是 authlib-injector 零改接入的关键边界，因此存在明确的契约冻结约束：

- 不得破坏响应字段与语义：
  - metadata 必须包含 serverName、implementationName、implementationVersion、links、skinDomains、signaturePublickey。
  - 未知资源返回 204，而不是 4xx/5xx。
  - 非 JSON POST 返回 200 + error 体。
  - textures 属性为空时必须序列化 `{}`。
  - timestamps 为毫秒，UUID 为 32 位小写十六进制。
- 必须通过 yggdrasil-connect 基线测试：
  - 认证、刷新、校验、登出、加入、hasJoined、profile、批量 profile 的行为需与上游或 yggc 期望一致。
  - 访问日志必须是 best-effort，不能改变 wire 响应。
- 安全与稳定性约束：
  - Fallback 必须禁止重定向、限制响应大小、拒绝私有地址。
  - ClientIP 必须正确处理可信代理、伪造 XFF、IPv4/IPv6。
  - TTL 必须遵循双窗口语义，refresh 可恢复 soft-expired 但不可恢复 fully-expired。
  - authenticate 必须受速率限制与 same-username gap 保护。

这些约束由 http_test、fallback_test、clientip_test、ttl_test、accesslog_test 共同固化，新增行为应优先补充测试，而不是绕过现有断言。

**章节来源**
- [http_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/http_test.go#L1-L200)
- [fallback_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/fallback_test.go#L1-L200)
- [clientip_test.go:1-79](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/clientip_test.go#L1-L79)
- [ttl_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/ttl_test.go#L1-L200)
- [accesslog_test.go:1-127](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/internal/ygg/accesslog_test.go#L1-L127)

## 结论
SkinNexus 的 Yggdrasil 兼容层是一个面向兼容性的适配层：它以 `/api/yggdrasil/**` 暴露标准端点，用 LocalSigner 完成纹理签名，用 Service 统一认证与会话语义，用 Fallback 兜住 Mojang 正式账户，用 ratelimit 保护认证入口，并用访问日志提供可观测性。

对运维者而言，关键配置项包括：
- metadata 中的 serverName、homepage、register、skinDomains。
- LocalSigner 私钥路径。
- ygg_rate_limit、ygg_tokens_limit、ygg_search_profile_max。
- ygg_mojang_fallback 开关。
- 访问日志输出目标。

对开发者而言，改动任何端点行为、响应字段、错误码、TTL 语义、ClientIP 行为或 fallback 策略时，都必须以 yggdrasil-connect 基线测试与现有契约测试为最终依据，确保 authlib-injector 与 Minecraft 客户端的兼容面不被破坏。
