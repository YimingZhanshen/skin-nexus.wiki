# OIDC 设备码免密登录

**本文引用的文件**
- [provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go)
- [client.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go)
- [backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go)
- [storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go)
- [jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go)
- [keyfile.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go)
- [userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go)
- [config.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go)
- [main.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与复杂度](#性能与复杂度)
8. [配置项](#配置项)
9. [典型流程](#典型流程)
10. [故障排查](#故障排查)
11. [结论](#结论)

## 简介
本模块为 SkinNexus 提供内置的 OAuth2/OIDC 设备码免密登录能力，替代旧版 Janus sidecar。其内核基于 `zitadel/oidc/v3`，通过自定义 `op.Storage`、`op.Client` 和路由包装器，把 Zitadel 引擎接入 SkinNexus 的数据库后端、Yggdrasil 外置登录流程与审计系统。

关键设计要点：
- **双态令牌**：OIDC access_token 是 RS256 JWT；同一字符串被 Yggdrasil `/sessionserver/join` 与 `/authserver/validate` 直接复用。
- **设备码 flow**：客户端向 `/device_authorization` 申请 device_code，轮询 `/oauth/token` 获取 access_token 与 refresh_token。
- **refresh 轮换**：使用 opaque refresh token，每次刷新原子撤销旧行并插入新行。
- **jti ledger**：access_token 以 jti 落库，吊销时按 jti 或用户维度失效。
- **ProfileSource**：注入 selectedProfile / availableProfiles，用于 id_token、userinfo 与 access_token 私有声明。
- **Shared Client**：启动时 upsert 一个无 secret 的公开 launcher client，由 discovery 文档中的 `shared_client_id` 暴露。
- **Yggdrasil 集成**：通过 `NewYggTokenResolver` 把 OIDC JWT 解析为 Yggdrasil session token。

## 项目结构
OIDC 相关代码集中在 `server/internal/oidc`，由 `server/cmd/skin-nexus/main.go` 在启动期装配，并通过 `Config` 读取环境变量。

```mermaid
graph TB
    Main["启动器 main.go<br/>加载配置、构建存储、注册路由"] --> Config["配置 config.go<br/>SKIN_OIDC_* 环境变量"]
    Main --> KeyFile["密钥 keyfile.go<br/>LoadOrCreateKey"]
    Main --> Provider["提供者 provider.go<br/>Zitadel OP + 路由包装"]
    Provider --> Storage["适配器 storage.go<br/>op.Storage + 设备状态映射"]
    Provider --> ClientAdapter["客户端 client.go<br/>op.Client 适配"]
    Storage --> Backend["持久化接口 backend.go<br/>Client/Auth/Token/Device"]
    Main --> JWT["JWT 解析 jwt.go<br/>RS256 + jti ledger"]
    Provider --> UserAPI["授权应用 userapi.go<br/>列出与吊销令牌"]
```

**图示来源**
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)
- [config.go:157-164](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L157-L164)
- [provider.go:55-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L55-L148)
- [storage.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L120)
- [client.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go#L1-L101)
- [backend.go:1-152](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go#L1-L152)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L1-L110)

**章节来源**
- [provider.go:1-544](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L1-L544)
- [client.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go#L1-L101)
- [backend.go:1-152](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go#L1-L152)
- [storage.go:1-582](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L1-L582)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)
- [keyfile.go:1-48](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go#L1-L48)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L1-L110)
- [config.go:1-278](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L1-L278)
- [main.go:1-1191](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L1-L1191)

## 核心组件
- **Provider**：持有 zitadel 引擎、Storage、Backend、SessionResolver 与 Audit 回调；负责挂载 OIDC 路由、发现文档、设备表单 API。
- **Storage**：实现 `op.Storage` 与设备授权存储，桥接 jti ledger、opaque refresh token、profile claims 与设备状态缓存。
- **client 适配器**：把 `ClientRecord` 映射为 Zitadel 的 `op.Client`，区分 public client（无 secret）与 confidential client。
- **Backend 接口**：抽象客户端、授权请求、access_token、refresh_token、设备授权等所有持久化操作。
- **JWT 解析器**：独立于 Zitadel 的 RS256 验证路径，用于 Yggdrasil 场景；同时支持 userinfo bearer 校验。
- **密钥加载器**：首启生成 RSA-4096 PEM，后续重启复用；与纹理签名密钥分离。
- **授权应用 API**：用户登录后列出当前活跃 OIDC 授权，并按 jti 或全部吊销。

**章节来源**
- [provider.go:23-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L23-L148)
- [storage.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L120)
- [client.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go#L1-L101)
- [backend.go:18-152](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go#L18-L152)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)
- [keyfile.go:1-48](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go#L1-L48)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L1-L110)

## 架构总览

```mermaid
sequenceDiagram
    participant Launcher as "启动器"
    participant OP as "Provider 路由"
    participant Engine as "Zitadel op.Provider"
    participant Store as "Storage + Backend"
    participant Web as "站点页面 /device"
    participant Ygg as "Yggdrasil 服务"

    Launcher->>OP: GET /.well-known/openid-configuration
    OP-->>Launcher: issuer + endpoints + shared_client_id

    Launcher->>Engine: POST /device_authorization
    Engine->>Store: SaveDeviceAuth(device_code, user_code)
    Engine-->>Launcher: {device_code, user_code, verification_uri}

    Launcher->>Engine: POST /oauth/token (grant_type=device_code)
    Engine->>Store: GetDeviceAuthorizatonState(device_code)
    Store-->>Engine: authorization_pending / denied / approved
    Engine-->>Launcher: error 或继续轮询

    Note over Web: 用户在站点完成登录、同意、选择角色

    Launcher->>Engine: POST /oauth/token (poll)
    Engine->>Store: CreateAccessAndRefreshTokens
    Store->>Store: RotateRefreshToken(old,new)
    Engine-->>Launcher: access_token(JWT), refresh_token

    Launcher->>Ygg: 用 access_token 调用 join/validate
    Ygg->>Store: NewYggTokenResolver 解析 JWT + jti
    Store-->>Ygg: ygg.Token{AccessToken:"jti:<jti>", UserID, SelectedPID}
```

**图示来源**
- [provider.go:120-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L120-L148)
- [provider.go:150-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L150-L200)
- [storage.go:483-582](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L483-L582)
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)

## 详细组件分析

### Provider：Zitadel 内核与路由桥接
Provider 负责：
- 构造 `op.Config`，启用 PKCE S256、authorization_code、refresh_token、device_code。
- 设置支持的 scope 与 claim，包括 `Yggdrasil.PlayerProfiles.Read`、`Yggdrasil.PlayerProfiles.Select`、`Yggdrasil.Server.Join`。
- 将 OIDC 自有路径挂载到独立 mux，其余请求交给 SPA handler，避免与主路由冲突。
- Discovery 文档动态注入 `shared_client_id`、`token_endpoint_auth_methods_supported`、scope/claim 列表。
- 暴露 `/device.html`、`/api/v1/oidc/`、`/authorize`、`/oauth/token`、`/device_authorization`、`/keys` 等端点。

```mermaid
classDiagram
    class Provider {
        -Config cfg
        -Storage storage
        -op.Provider engine
        -Backend backend
        +SessionResolver(ctx, sessionToken) int64
        +Audit(event, detail) void
        +SeedSharedClient(ctx) error
        +Wrap(next) http.Handler
        +DiscoveryHandler() http.Handler
        +UserinfoHandler() http.Handler
        +DeviceFormHandler() http.Handler
        +DeviceAPIHandler() http.Handler
    }
    Provider --> Storage : "创建令牌、填充声明"
    Provider --> Backend : "管理客户端与令牌"
    Provider --> op.Provider : "委托 Zitadel"
```

**图示来源**
- [provider.go:23-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L23-L148)

**章节来源**
- [provider.go:55-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L55-L148)
- [provider.go:150-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L150-L200)

### Client 适配器：Public Client 与 Secret 桥接
`client` 类型把数据库中的 `ClientRecord` 转换为 Zitadel 的 `op.Client`：
- 无 `SecretHash` 表示公开 launcher client，认证方法为 `none`。
- 有 secret 时使用 `client_secret_post`，兼容旧客户端。
- redirect_uri 采用精确匹配策略。
- grant_types 透传数据库记录，允许 `urn:ietf:params:oauth:grant-type:device_code`、`refresh_token`、`authorization_code`。
- access_token 类型为 JWT，以便 Yggdrasil 直接复用。
- `IDTokenUserinfoClaimsAssertion()` 开启后，selectedProfile 等私有声明可进入 id_token。

```mermaid
classDiagram
    class ClientRecord {
        +string ID
        +string SecretHash
        +string Name
        +[]string RedirectURIs
        +[]string GrantTypes
        +[]string Scopes
    }
    class client {
        -ClientRecord rec
        -string loginURL
        +GetID() string
        +RedirectURIs() []string
        +ApplicationType() ApplicationType
        +AuthMethod() AuthMethod
        +ResponseTypes() []ResponseType
        +GrantTypes() []GrantType
        +LoginURL(string) string
        +AccessTokenType() AccessTokenType
        +IDTokenLifetime() time.Duration
        +IsScopeAllowed(scope) bool
        +IDTokenUserinfoClaimsAssertion() bool
    }
    client --> ClientRecord : "读取"
```

**图示来源**
- [client.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go#L1-L101)
- [backend.go:25-43](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go#L25-L43)

**章节来源**
- [client.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go#L1-L101)

### Storage：令牌、声明与设备状态
Storage 承担三类职责：
1. **Zitadel 存储适配器**：保存 auth_request、access_token、refresh_token，并处理吊销与注销。
2. **ProfileSource 注入**：通过 `PlayerBrief` 与 `UserBrief` 填充 `selectedProfile`、`availableProfiles`、email、nickname 等。
3. **设备状态缓存**：维护 `map[*op.DeviceAuthorizationState]pidEntry`，把已批准设备的 selected_profile 从 `GetDeviceAuthorizatonState` 传到后续的 `CreateAccessToken`。

```mermaid
flowchart TD
    Start(["令牌创建入口"]) --> Kind{"请求类型"}
    Kind -->|设备授权| Device["从 devPID 取 selected_pid"]
    Kind -->|refresh| Refresh["从 refreshTokenRequest 取 selected_pid"]
    Kind -->|授权码| Code["从 authRequest 取 selected_pid"]
    Device --> Build["构造 AccessTokenRecord"]
    Refresh --> Build
    Code --> Build
    Build --> JTI["写入 jti 到后端"]
    JTI --> RT{"是否已有 refresh_token?"}
    RT -->|是| Rotate["RotateRefreshToken(old, new)"]
    RT -->|否| SaveRT["SaveRefreshToken(new)"]
    Rotate --> Done(["返回 access_token + refresh_token"])
    SaveRT --> Done
```

**图示来源**
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [storage.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L120)

**章节来源**
- [storage.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L120)
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [storage.go:483-582](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L483-L582)

### Backend 接口：统一持久化契约
Backend 定义所有 OIDC 实体表的操作契约，包括：
- 客户端注册、查询、删除。
- 授权码流中间态。
- jti 访问令牌存取与吊销。
- opaque refresh token 存取、轮换与吊销。
- 设备授权码的创建、查询、更新与一次性消费。
- 健康检查。

该接口使测试可使用内存 double，生产使用 MySQL/SQLite/Postgres 实现。

**章节来源**
- [backend.go:18-152](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go#L18-L152)

### JWT 与 Opaque Token 双态解析
System 需要两套解析逻辑：
- **OIDC access_token**：由 Zitadel 签发，格式为 RS256 JWT。
- **Yggdrasil 会话令牌**：直接使用同一个 access_token 字符串，因此必须能被 Yggdrasil 服务端解析。

`jwt.go` 提供独立的解析路径：
1. 拆分为三段 base64url。
2. 解析 header，仅接受 `RS256`。
3. 手动计算 SHA256 签名并用 RSA 私钥公钥验签。
4. 解码 payload，校验 `iss`、`exp`、`iat`、`sub`、`jti`。
5. 查 jti ledger，确认未吊销且未过期。
6. 若要求加入游戏，则检查 scope 中是否包含 `Yggdrasil.Server.Join`。
7. 返回 `ygg.Token`，其中 `AccessToken` 标准化为 `jti:<jti>`。

```mermaid
flowchart TD
    In(["接收原始 token"]) --> Split["分割为三部分"]
    Split --> ValidParts{"是否为三段？"}
    ValidParts -->|否| NotJOSE["返回 ErrNotJOSE"]
    ValidParts -->|是| Header["解码并校验 alg=RS256"]
    Header --> VerifySig["SHA256 验签"]
    VerifySig --> Claims["解码 claims"]
    Claims --> IssuerOK{"iss == configured issuer"}
    IssuerOK -->|否| Invalid["返回 ErrTokenInvalid"]
    IssuerOK --> ExpOK{"未过 exp 且允许 60s 偏移"}
    ExpOK -->|否| Invalid
    ExpOK --> Ledger["根据 jti 查询 ledger"]
    Ledger --> Found{"找到且未吊销、未过期"}
    Found -->|否| Invalid
    Found --> JoinCheck{"是否需要 Server.Join ?"}
    JoinCheck -->|需要且缺失| Invalid
    JoinCheck --> OK["返回 ygg.Token"]
```

**图示来源**
- [jwt.go:40-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L40-L154)

**章节来源**
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)

### Shared Client 种子与 client secret 验证桥接
Shared Client 是 launcher 使用的公开 OAuth client：
- 默认 ID 为 `2`，可通过 `SKIN_OIDC_SHARED_CLIENT_ID` 覆盖。
- `SeedSharedClient` 通过可选的 `EnsureOidcClient` 方法 upsert 一行 `ClientRecord`，授予 device_code、refresh_token、authorization_code。
- 公开 client 没有 `SecretHash`，所以 `AuthorizeClientIDSecret` 会拒绝任何 secret 尝试。
- 对 confidential client，secret 比较通过可注入的 `verifyClientSecret` 函数完成，默认回退为相等比较；启动期由 main 注入 PHC 验证器。

```mermaid
sequenceDiagram
    participant Main as "main.go"
    participant Provider as "Provider"
    participant Backend as "Backend"
    participant Zitadel as "op.Storage"

    Main->>Provider: SeedSharedClient(ctx)
    Provider->>Backend: EnsureOidcClient(ClientRecord)
    Backend-->>Provider: ok
    Provider-->>Main: done

    Note over Zitadel: 公开 client 无 secret，confidential client 走 verifyClientSecret
```

**图示来源**
- [provider.go:110-118](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L110-L118)
- [storage.go:120-140](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L120-L140)
- [storage.go:568-578](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L568-L578)
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)

**章节来源**
- [provider.go:110-118](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L110-L118)
- [storage.go:120-140](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L120-L140)
- [storage.go:568-578](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L568-L578)
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)

### ProfileSource 注入 PlayerBrief
`ProfileSource` 通过函数字段解耦 oidc 包与 store 的具体类型：
- `Players(ctx, uid)` 返回用户的角色列表，每条含 `id`、`uuid`、`name`。
- `User(ctx, uid)` 返回用户信息，含 nickname、email、email_verified。
- 声明填充逻辑：
  - `availableProfiles` 始终来自 Players。
  - `selectedProfile` 只在存在匹配的 SelectedPID 时出现。
  - email/nickname 按 scope 条件放入 userinfo。
  - selectedProfile/availableProfiles 进入 id_token 与 access_token 私有声明。

```mermaid
classDiagram
    class ProfileSource {
        +Players(ctx, uid) []PlayerBrief
        +User(ctx, uid) UserBrief
    }
    class PlayerBrief {
        +int64 ID
        +string UUID
        +string Name
    }
    class UserBrief {
        +int64 ID
        +string Nickname
        +string Email
        +bool EmailVerified
    }
    class Storage {
        -profiles ProfileSource
        -privateClaims(uid, pid, scopes) map
        -fillUserinfo(userinfo, uid, pid, scopes) error
    }
    Storage --> ProfileSource : "注入"
    ProfileSource --> PlayerBrief : "返回"
    ProfileSource --> UserBrief : "返回"
```

**图示来源**
- [storage.go:41-70](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L70)
- [storage.go:360-470](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L360-L470)

**章节来源**
- [storage.go:41-70](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L70)
- [storage.go:360-470](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L360-L470)

### 审计回调
Provider 提供 nil-safe 的 `auditEvent`：
- 当 `Audit` 回调为 nil 时跳过日志（便于测试）。
- 实际使用中由 main 注入审计日志实现。
- 当前审计事件包括：
  - 设备审批/拒绝。
  - 批量吊销 OIDC 令牌。
  - 单条 jti 吊销及关联的 refresh token 范围。

```mermaid
flowchart TD
    Event["安全事件"] --> Check{"Audit 回调是否存在？"}
    Check -->|否| Skip["静默跳过"]
    Check -->|是| Emit["调用 Audit(event, detail)"]
```

**图示来源**
- [provider.go:33-44](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L33-L44)
- [provider.go:380-400](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L380-L400)
- [userapi.go:80-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L80-L110)

**章节来源**
- [provider.go:33-44](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L33-L44)
- [provider.go:380-400](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L380-L400)
- [userapi.go:80-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L80-L110)

## 依赖关系分析

```mermaid
graph LR
    Config["config.go"] --> Main["main.go"]
    KeyFile["keyfile.go"] --> Main
    Main --> Provider["provider.go"]
    Provider --> Storage["storage.go"]
    Provider --> Client["client.go"]
    Storage --> Backend["backend.go"]
    Main --> JWT["jwt.go"]
    Provider --> UserAPI["userapi.go"]
```

**图示来源**
- [config.go:157-164](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L157-L164)
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)
- [provider.go:55-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L55-L148)
- [storage.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L41-L120)
- [client.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/client.go#L1-L101)
- [backend.go:18-152](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/backend.go#L18-L152)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L1-L110)

**章节来源**
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)
- [config.go:157-164](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L157-L164)

## 性能与复杂度
- **jti 查找**：每次 Yggdrasil 验证都执行一次 `GetAccessToken`，时间复杂度取决于后端索引；建议按 jti 建立唯一索引。
- **refresh 轮换**：`RotateRefreshToken` 需要原子地撤销旧行并插入新行，避免并发刷新产生多个有效 refresh token。
- **设备状态缓存**：`devPID` 最多保留 64 个条目，超过阈值按最近 15 分钟清理，降低内存占用。
- **设备轮询间隔**：默认 5 秒，可由 `DevicePollSecs` 调整。
- **设备有效期**：默认 10 分钟，与 Janus parity 保持一致。
- **签名算法**：固定 RS256，避免多算法分支成本。
- **Scope 判定**：按空格分隔字符串扫描，适合少量 scope 列表。

[本节为通用性能说明，不直接分析具体代码片段]

## 配置项
主要环境变量如下：

| 变量 | 默认值 | 含义 |
|---|---|---|
| `SKIN_OIDC_ENABLED` | `false` | 是否启用 OIDC 设备码免密登录 |
| `SKIN_OIDC_ISSUER` | 跟随 `SKIN_BASE_URL` | OIDC issuer，必须是最终对外地址 |
| `SKIN_OIDC_SIGN_KEY` | `<data>/oidc-key.pem` | OIDC JWT 签名私钥，首次启动自动生成 |
| `SKIN_OIDC_SHARED_CLIENT_ID` | `2` | discovery 文档中公开的 launcher client ID |
| `SKIN_BASE_URL` | `http://localhost:8080` | 站点基址，OIDC issuer 默认从此推导 |
| `SKIN_DATA_DIR` | `./data` | 数据根目录，密钥、主题、插件等位于其下 |

注意：
- `SKIN_OIDC_ISSUER` 只认显式环境变量，不会自动跟随面板 `site_url`。
- `SKIN_OIDC_SIGN_KEY` 必须备份；更换后历史 JWT 无法再被 Yggdrasil 验证。
- `SKIN_OIDC_ENABLED=false` 时不加载 OIDC 密钥、不注册 OIDC 路由。
- 共享客户端 ID 一般保持默认值，除非另有 launcher 侧约定。

**章节来源**
- [config.go:157-164](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L157-L164)
- [config.go:1-278](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L1-L278)
- [keyfile.go:1-48](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go#L1-L48)
- [provider.go:55-118](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L55-L118)

## 典型流程

### 启动阶段
1. 加载 `config.Load()`，解析 `SKIN_OIDC_ENABLED`、`SKIN_OIDC_ISSUER`、`SKIN_OIDC_SIGN_KEY`、`SKIN_OIDC_SHARED_CLIENT_ID`。
2. 打开数据库 store。
3. 若启用 OIDC：
   - 调用 `oidc.LoadOrCreateKey` 加载或生成 RS-4096 PEM。
   - 调用 `oidc.New(backend, ProfileSource, Config)` 构建 Provider。
   - 调用 `SeedSharedClient` 确保公开 launcher client 存在。
   - 调用 `NewYggTokenResolver` 注册 Yggdrasil token resolver。
   - 将 Provider 路由挂载到 `/api/v1/oidc/` 与其他 OIDC 路径。

```mermaid
sequenceDiagram
    participant CLI as "命令行"
    participant Main as "main.go"
    participant Config as "config.go"
    participant Store as "store"
    participant OIDC as "oidc.Provider"

    CLI->>Main: 启动
    Main->>Config: Load()
    Config-->>Main: Config{OIDCEnabled, OIDCIssuer, OIDCSignKey, SharedClientID}
    Main->>Store: Open(DSN)
    alt OIDCEnabled
        Main->>OIDC: LoadOrCreateKey(OIDCSignKey)
        Main->>OIDC: New(backend, ProfileSource, Config)
        Main->>OIDC: SeedSharedClient(ctx)
        Main->>OIDC: NewYggTokenResolver(...)
        Main->>OIDC: Wrap(root)
    end
```

**图示来源**
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)
- [config.go:157-164](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L157-L164)
- [keyfile.go:1-48](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go#L1-L48)
- [provider.go:55-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L55-L148)

**章节来源**
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)
- [config.go:157-164](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/config/config.go#L157-L164)
- [keyfile.go:1-48](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go#L1-L48)

### 设备码登录流程
1. 启动器向 `/device_authorization` 发送 `client_id=shared_client_id` 与 scope。
2. 服务端返回 `device_code`、`user_code`、`verification_uri`、`verification_uri_complete`、`interval`。
3. 启动器引导用户打开 `verification_uri_complete`，在站点完成登录、同意、选择角色。
4. 启动器周期性轮询 `/oauth/token`，grant_type=`urn:ietf:params:oauth:grant-type:device_code`。
5. 服务端在设备状态变为 approved 后，创建 access_token（JWT）与 refresh_token（opaque），并写入 jti ledger。
6. 启动器将 access_token 原样传给 Yggdrasil `/sessionserver/join` 与 `/authserver/validate`。

```mermaid
sequenceDiagram
    participant Launcher as "启动器"
    participant OP as "Provider/Zitadel"
    participant Site as "站点登录页"
    participant Ygg as "Yggdrasil"

    Launcher->>OP: POST /device_authorization
    OP-->>Launcher: device_code, user_code, verification_uri

    Launcher->>Site: 打开 verification_uri_complete
    Site->>Site: 用户登录、同意、选择角色
    Site->>OP: 标记设备授权为 approved

    loop 轮询 interval
        Launcher->>OP: POST /oauth/token (device_code)
        alt 尚未批准
            OP-->>Launcher: authorization_pending
        else 已批准
            OP-->>Launcher: access_token, refresh_token
        end
    end

    Launcher->>Ygg: access_token -> join/validate
    Ygg->>Ygg: RS256 解析 + jti 校验
```

**图示来源**
- [provider.go:120-148](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L120-L148)
- [provider.go:285-392](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L285-L392)
- [storage.go:483-582](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L483-L582)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)

**章节来源**
- [provider.go:285-392](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L285-L392)
- [storage.go:483-582](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L483-L582)
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)

### Refresh 轮换流程
1. 启动器携带 refresh_token 调用 `/oauth/token`。
2. Storage 先查询旧 refresh token；若不存在则拒绝，防止未知 token 凭空获得新 grant。
3. 成功时调用 `RotateRefreshToken` 原子撤销旧行并插入新行。
4. 新 refresh_token 与新的 access_token 一起返回。
5. 注销时 `TerminateSession` 同时吊销 access_tokens 与 refresh_tokens。

```mermaid
flowchart TD
    Start(["刷新请求"]) --> Lookup["GetRefreshToken(token)"]
    Lookup --> Exists{"存在且未吊销、未过期？"}
    Exists -->|否| Reject["返回 ErrInvalidRefreshToken"]
    Exists -->|是| Mint["创建新 jti + 新 refresh_token"]
    Mint --> Rotate["RotateRefreshToken(old, new)"]
    Rotate --> Success["返回新 access_token + refresh_token"]
```

**图示来源**
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [storage.go:360-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L360-L420)

**章节来源**
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [storage.go:360-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L360-L420)

### Yggdrasil 外置登录桥接
Yggdrasil 不需要知道 OIDC：它只看到 access_token 字符串。SkinNexus 通过 `NewYggTokenResolver` 将其解释为 OIDC JWT：
- 验签失败 → `ErrTokenInvalid`。
- 非 JWT 格式 → `ErrNotJOSE`，供上层决定是否走 opaque token 回退。
- jti 不存在、已吊销或过期 → `ErrTokenInvalid`。
- 缺少 `Yggdrasil.Server.Join` → `ErrTokenInvalid`。
- 成功后返回 `ygg.Token`，其中 `AccessToken` 规范化为 `jti:<jti>`，便于 join session 表短键化。

**章节来源**
- [jwt.go:1-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L1-L154)
- [main.go:380-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L380-L393)

## 故障排查

### device_code 过期
- 现象：轮询返回错误或长时间等待后失败。
- 原因：设备授权记录有 `ExpiresAt`，默认 10 分钟；过期后不再可用。
- 排查：
  - 检查 `DeviceLifetime` 配置。
  - 确认用户是否在有效期内完成登录与同意。
  - 检查后端设备授权记录是否已被 `ConsumeDeviceAuth` 消耗。
- 处理：重新发起 `/device_authorization`。

**章节来源**
- [provider.go:60-70](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L60-L70)
- [storage.go:483-540](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L483-L540)

### refresh 轮换失败
- 现象：刷新 access_token 时报无效 refresh token。
- 可能原因：
  - refresh token 已被吊销或过期。
  - 并发刷新导致 race，后发方拿到旧 token。
  - 旧 refresh token 不存在，代码明确拒绝。
- 排查：
  - 检查 refresh token 是否已被 `RevokeRefreshToken` 或 `RevokeUserRefreshTokens` 撤销。
  - 检查 `RotateRefreshToken` 是否成功。
  - 检查是否存在重复刷新请求。
- 处理：让客户端重新走设备码流程获取新 pair。

**章节来源**
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [storage.go:360-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L360-L420)

### JTI 重复或重复使用
- 现象：Yggdrasil 拒绝 token，或吊销后仍能登录。
- 机制：
  - jti 由 `newID()` 生成随机 32 位十六进制字符串。
  - 每个 access_token 对应一条 `AccessTokenRecord`。
  - 吊销后 `RevokedAt` 非零，验证路径拒绝。
  - 设备授权状态在一次批准后通过 `ConsumeDeviceAuth` 原子消费，防止同一设备状态反复 mint。
- 排查：
  - 检查 jti ledger 是否存在对应行。
  - 检查 `RevokedAt` 与 `ExpiresAt`。
  - 检查设备授权是否被多次批准。
- 处理：重新登录；必要时检查后端事务一致性。

**章节来源**
- [storage.go:273-360](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L273-L360)
- [storage.go:515-540](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/storage.go#L515-L540)
- [jwt.go:60-154](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L60-L154)

### OIDC 客户端未注册
- 现象：launcher 无法从 discovery 获取 `shared_client_id`，或认证失败。
- 原因：
  - `SKIN_OIDC_ENABLED=false`，Provider 未启动。
  - `SeedSharedClient` 失败，后端不支持 `EnsureOidcClient`。
  - 数据库中没有对应 client 行。
- 排查：
  - 检查 `SKIN_OIDC_ENABLED`。
  - 检查 `SeedSharedClient` 返回值。
  - 检查后端是否实现 `EnsureOidcClient`。
  - 检查 admin 面板中的 OIDC clients 列表。
- 处理：启用 OIDC 并确保 seed 成功；必要时通过管理接口注册客户端。

**章节来源**
- [provider.go:110-118](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L110-L118)
- [main.go:344-393](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L344-L393)

### 密钥问题
- 现象：JWT 验签失败、Yggdrasil 拒绝 token。
- 原因：
  - `SKIN_OIDC_SIGN_KEY` 丢失或被替换。
  - PEM 格式不是 PKCS#1 或 PKCS#8。
  - 首次启动未生成 `oidc-key.pem`。
- 排查：
  - 检查密钥文件是否存在且权限正确。
  - 检查是否生成了新的 OIDC 密钥但与历史 token 不一致。
  - 确认与纹理签名密钥分开。
- 处理：恢复备份密钥；不要混用纹理签名密钥。

**章节来源**
- [keyfile.go:1-48](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/keyfile.go#L1-L48)
- [jwt.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/jwt.go#L60-L120)

### 审计日志缺失
- 现象：设备审批、令牌吊销无审计记录。
- 原因：Provider 的 `Audit` 回调为 nil。
- 排查：确认 main 启动期是否注入审计回调。
- 处理：在启动链路中绑定审计日志实现。

**章节来源**
- [provider.go:33-44](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/provider.go#L33-L44)
- [userapi.go:80-110](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/oidc/userapi.go#L80-L110)

## 结论
SkinNexus 的 OIDC 设备码免密登录以 `zitadel/oidc/v3` 为核心，通过 `Provider`、`Storage`、`client` 适配器与 `Backend` 接口，把 OIDC 能力嵌入现有用户体系与 Yggdrasil 外置登录流程。其关键优势是：
- 单一 access_token 同时作为 OIDC 凭证与 Yggdrasil 会话凭证。
- refresh token 轮换与 jti ledger 提供强一致的吊销语义。
- ProfileSource 解耦 profile 数据来源，保证 selectedProfile 在多 grant 间一致。
- Shared Client 简化 launcher 初始化，无需预配 secret。
- 审计回调为安全事件提供可扩展记录点。

部署时应重点关注 `SKIN_OIDC_ENABLED`、`SKIN_OIDC_ISSUER`、`SKIN_OIDC_SIGN_KEY` 与 `SKIN_OIDC_SHARED_CLIENT_ID`，并确保后端能够持久化所有 OIDC 实体。遇到设备码过期、refresh 轮换失败、JTI 重复或客户端未注册问题时，应按上述排查路径定位到存储层或配置层。
