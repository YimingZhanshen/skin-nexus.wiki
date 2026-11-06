# OIDC 设备码免密登录

**本文引用的文件**
- [provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go)
- [backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/backend.go)
- [client.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/client.go)
- [storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go)
- [jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go)
- [userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/userapi.go)
- [env.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/env.go)
- [main.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go)
- [oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc.go)
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go)
- [oidc_refresh_digest_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc_refresh_digest_test.go)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发特性](#性能与并发特性)
8. [配置项说明](#配置项说明)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介
本文档围绕 SkinNexus 的 OIDC 设备码免密登录能力展开，解释其如何基于 `zitadel/oidc/v3` 提供完整的设备授权流程，并把生成的 JWT access token 同时作为 Yggdrasil 游戏会话令牌使用。文档覆盖以下要点：

- 内核与内置 Provider：`zitadel/oidc/v3` 引擎、路由封装、发现文档、密钥分发。
- 设备码 Flow：RFC 8628 设备码申请、用户页面审批、轮询获取 `access_token` + `refresh_token`。
- Token 双态解析：JWT access token 直接作为 Yggdrasil 令牌；refresh token 以不透明值轮换存储。
- Shared Client 种子与客户端密钥桥接：公共 launcher 通过 discovery `shared_client_id` 无密钥认证。
- ProfileSource 注入 PlayerBrief：把玩家列表与已选角色写入 id_token/access token。
- Backend 存储接口：jti ledger、opaque refresh token、device auth、授权请求。
- 审计回调与“已授权应用”管理 API。
- 常见问题：device_code 过期、refresh 轮换失败、JTI 重复、OIDC 客户端未注册。

## 项目结构
OIDC 相关代码集中在 `server/internal/oidc`，由启动器 `server/cmd/skin-nexus/main.go` 装配，持久化契约由 `server/internal/oidc/backend.go` 定义，数据库实现位于 `server/internal/store/oidc.go`，Yggdrasil 集成在 `server/internal/ygg/service.go`。

```mermaid
graph TB
    Launcher["启动器 / 浏览器"] --> Discovery[".well-known/openid-configuration"]
    Launcher --> DeviceAuth["POST /device_authorization"]
    Launcher --> Poll["轮询 POST /oauth/token<br/>grant_type=device_code"]
    Browser["用户浏览器"] --> DevicePage["/device.html 或 SPA /device"]
    Browser --> Approve["批准 / 拒绝 设备授权"]
    Provider["Provider 路由封装"] --> Engine["zitadel/oidc/v3 引擎"]
    Storage["Storage 适配器"] --> Backend["Backend 接口"]
    Backend --> DB["数据库 oidc_* 表"]
    Provider --> UserAPI["/api/v1/oidc/* 管理端点"]
    Ygg["ygg.Service"] --> JWTResolver["NewYggTokenResolver"]
    JWTResolver --> Ledger["jti 访问令牌台账"]
```

**图表来源**
- [provider.go:84-137](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L137)
- [provider.go:139-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L139-L183)
- [storage.go:152-206](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L152-L206)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

**章节来源**
- [provider.go:24-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L24-L183)
- [backend.go:10-152](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/backend.go#L10-L152)
- [main.go:367-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L367-L416)

## 核心组件
- **Provider**：持有 zitadel 引擎、Storage、Backend、审计回调与会话解析器，负责挂载 OIDC 路径并包装发现文档。
- **Storage**：实现 `op.Storage` 与 `op.DeviceAuthorizationStorage`，把 zitadel 的请求类型映射到内部记录，并负责 JWT 签名键、客户端查找、token 创建、refresh 轮换、userinfo/claims 填充。
- **Backend**：持久化契约，包含客户端、授权请求、access token（jti ledger）、refresh token、device auth 等记录模型。
- **client 适配层**：把 `ClientRecord` 转换为 zitadel `op.Client`，声明 public client、RS256 JWT access token、自定义 claims。
- **JWT 解析器**：独立于 zitadel 校验 RS256 access token，检查 issuer、exp、jti ledger、`Yggdrasil.Server.Join` scope，并把 jti 映射为 Yggdrasil 短 key。
- **UserAPI**：列出当前用户的活跃 OIDC 授权并支持按 jti 或全部吊销。

**章节来源**
- [provider.go:24-62](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L24-L62)
- [storage.go:32-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L32-L60)
- [backend.go:17-152](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/backend.go#L17-L152)
- [client.go:12-101](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/client.go#L12-L101)
- [jwt.go:21-154](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L154)
- [userapi.go:12-110](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/userapi.go#L12-L110)

## 架构总览
整体控制流分为三层：

1. **HTTP 路由层**：Provider 把 `/.well-known/openid-configuration`、`/authorize`、`/oauth/token`、`/device_authorization`、`/keys`、`/device.html`、`/api/v1/oidc/*` 等路径交给 zitadel 引擎或自定义处理器。
2. **OIDC 业务层**：Storage 根据 grant 类型（authorization code、device code、refresh token）读取/写入 Backend 记录，并通过 ProfileSource 查询玩家信息填充 claims。
3. **外部集成层**：Yggdrasil 服务默认使用 opaque token 存储解析器，但启动时注入 `NewYggTokenResolver`，使 RS256 JWT access token 可被游戏服务器直接使用。**只有 `oidc.ErrNotJOSE` 才回退**到 opaque 查库：JWT 形态但验签失败的令牌不得降级到另一套权威（否则伪造签名换到一次库查询）。

```mermaid
sequenceDiagram
    participant L as "启动器"
    participant P as "Provider"
    participant E as "zitadel 引擎"
    participant S as "Storage"
    participant B as "Backend"
    participant D as "数据库"
    participant U as "用户浏览器"
    participant Y as "Yggdrasil 服务"

    L->>P: GET /.well-known/openid-configuration
    P->>E: 返回发现文档并注入 shared_client_id
    L->>P: POST /device_authorization
    P->>E: 设备授权请求
    E->>S: StoreDeviceAuthorization
    S->>B: SaveDeviceAuth
    B->>D: INSERT oidc_device_auths

    U->>P: 访问 /device.html 或 SPA /device
    U->>P: 批准设备授权
    P->>S: UpdateDeviceAuth(Done=true, UserID, SelectedPID)
    S->>B: UpdateDeviceAuth
    B->>D: UPDATE oidc_device_auths

    L->>P: POST /oauth/token (grant_type=device_code)
    P->>E: 轮询设备状态
    E->>S: GetDeviceAuthorizatonState
    S->>B: ConsumeDeviceAuth(首次成功消费)
    B->>D: UPDATE Done=1 + 单用标记
    S->>S: CreateAccessAndRefreshTokens
    S->>B: SaveAccessToken + SaveRefreshToken
    B->>D: INSERT jti ledger + refresh token
    E-->>L: {access_token, refresh_token, expires_in}

    Y->>P: 使用 access_token 调用游戏接口
    P->>S: VerifyBearer / userinfo
    S->>B: GetAccessToken(jti)
    B->>D: SELECT oidc_access_tokens
```

**图表来源**
- [provider.go:84-137](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L137)
- [provider.go:139-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L139-L183)
- [storage.go:423-517](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L423-L517)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

**章节来源**
- [provider.go:84-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L183)
- [storage.go:378-517](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L517)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

## 详细组件分析

### Provider：内置 OIDC 入口
Provider 负责：

- 构造 zitadel 引擎，启用 PKCE、refresh token、设备授权。
- 暴露受支持的 scopes 和 claims，包括 `Yggdrasil.PlayerProfiles.Read`、`Yggdrasil.PlayerProfiles.Select`、`Yggdrasil.Server.Join`。
- 将 `/device.html` 与 `/api/v1/oidc/*` 挂入自身 mux，其余路径转给 SPA。
- Discovery 文档注入 `shared_client_id`、`token_endpoint_auth_methods_supported: ["client_secret_post", "none"]`，让公共 launcher 无需 secret。
- 启动时调用 `SeedSharedClient`，向数据库 upsert 公共 launcher 客户端。

```mermaid
flowchart TD
    Start["Provider.New"] --> BuildEngine["构建 zitadel 引擎<br/>启用 device_code / refresh / PKCE"]
    BuildEngine --> Wrap["Wrap 挂载路由"]
    Wrap --> Discovery["/.well-known/openid-configuration"]
    Wrap --> Token["/oauth/token"]
    Wrap --> Device["/device_authorization"]
    Wrap --> Keys["/keys"]
    Wrap --> DeviceHTML["/device.html"]
    Wrap --> DeviceAPI["/api/v1/oidc/*"]
    Seed["SeedSharedClient"] --> DB["oidc_clients upsert"]
```

**图表来源**
- [provider.go:41-82](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L41-L82)
- [provider.go:84-137](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L137)
- [provider.go:139-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L139-L183)

**章节来源**
- [provider.go:24-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L24-L183)

### Storage：zitadel 与内部记录的桥梁
Storage 承担以下职责：

- 提供 RS256 签名键与 JWK。
- 通过 Backend 加载 `op.Client`，并桥接 `AuthorizeClientIDSecret` 做 confidential client 密钥校验。
- 处理 authorization code、device code、refresh token 三类 token 创建。
- 把 selected profile 从不同 request 类型中取出，写入 access token 的 private claims。
- 维护 device 授权的进程内 PID 缓存，避免每次轮询都查库。
- 实现 revoke、terminate session、userinfo、introspection。

```mermaid
classDiagram
    class Storage {
        -backend Backend
        -profiles ProfileSource
        -key *rsa.PrivateKey
        -kid string
        -issuer string
        -devPID map
        +SigningKey()
        +KeySet()
        +GetClientByClientID()
        +AuthorizeClientIDSecret()
        +CreateAccessToken()
        +CreateAccessAndRefreshTokens()
        +TokenRequestByRefreshToken()
        +TerminateSession()
        +RevokeToken()
        +GetPrivateClaimsFromRequest()
        +StoreDeviceAuthorization()
        +GetDeviceAuthorizatonState()
    }

    class Backend {
        <<interface>>
        +GetClient()
        +SaveAuthRequest()
        +SaveAccessToken()
        +GetAccessToken()
        +SaveRefreshToken()
        +RotateRefreshToken()
        +SaveDeviceAuth()
        +ConsumeDeviceAuth()
    }

    class ProfileSource {
        +Players(ctx, uid) []PlayerBrief
        +User(ctx, uid) UserBrief
    }

    class PlayerBrief {
        +int64 ID
        +string UUID
        +string Name
    }

    Storage --> Backend : "持久化"
    Storage --> ProfileSource : "注入玩家数据"
```

**图表来源**
- [storage.go:32-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L32-L60)
- [storage.go:152-206](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L152-L206)
- [storage.go:378-517](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L517)
- [backend.go:17-152](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/backend.go#L17-L152)

**章节来源**
- [storage.go:32-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L32-L60)
- [storage.go:152-206](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L152-L206)
- [storage.go:378-517](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L517)

### Refresh 轮换与 Opaque Token 存储
refresh token 是站点签发寿命最长的凭证，因此实现上做了三重保护：

1. **不透明值**：refresh token 字符串本身不在日志中暴露，且数据库中存的是摘要。
2. **轮换原子性**：`RotateRefreshToken` 撤销旧行并插入新行；若旧 token 已被其他并发请求抢先消费，则返回无效 refresh token。
3. **测试约束**：测试断言数据库列中不存在明文 refresh token，且 `GetRefreshToken` 仍返回调用方持有的原始值，保证旋转和吊销逻辑能匹配。

```mermaid
flowchart TD
    Start(["CreateAccessAndRefreshTokens"]) --> NewRT["生成不透明 refresh token"]
    NewRT --> HasOld{"是否携带 current_refresh_token?"}
    HasOld -->|否| SaveRT["保存新 refresh token"]
    HasOld -->|是| FetchOld["查询旧 refresh token"]
    FetchOld --> Found{"找到且未过期未吊销?"}
    Found -->|否| Reject["返回 ErrInvalidRefreshToken"]
    Found -->|是| Rotate["RotateRefreshToken(old, new)"]
    Rotate --> Race{"竞争获胜?"}
    Race -->|否| Reject
    Race -->|是| Return["返回 jti + newRT"]
    SaveRT --> Return
```

**图表来源**
- [storage.go:378-422](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L422)
- [oidc_refresh_digest_test.go:1-130](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc_refresh_digest_test.go#L1-L130)

**章节来源**
- [storage.go:378-422](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L422)
- [oidc_refresh_digest_test.go:1-130](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc_refresh_digest_test.go#L1-L130)

### JTI Ledger 与去重语义
access token 使用随机 `jti` 作为主标识，而不是把长串 JWT 本身存入 ledger。这带来两个好处：

- **去重与吊销粒度**：每个 access token 一行，revocation 精确到 jti。
- **Yggdrasil 短 key**：`JWTKey` 把 jti 规范化为 `jti:<jti>`，用于 join session 等短键场景。

去重并非阻止同一用户重复登录，而是确保每个 issued access token 有唯一 ledger entry；refresh token 轮换会撤销旧 refresh token，而旧 access token 直到 `ExpiresAt` 或显式 revoke 才失效。

```mermaid
flowchart TD
    Issue["CreateAccessToken"] --> GenJTI["生成随机 jti"]
    GenJTI --> SaveLedger["写入 oidc_access_tokens"]
    Use["VerifyBearer / NewYggTokenResolver"] --> Decode["解码 JWT 提取 jti"]
    Decode --> Lookup["查询 jti ledger"]
    Lookup --> Valid{"未吊销且未过期?"}
    Valid -->|是| Accept["允许使用"]
    Valid -->|否| Deny["拒绝"]
```

**图表来源**
- [storage.go:378-422](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L422)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

**章节来源**
- [backend.go:53-72](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/backend.go#L53-L72)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

### JWT 与 Opaque Token 双态解析
Yggdrasil 的 `Service.resolve` 默认通过 opaque token 查找本地存储；但在 OIDC 启用后，启动器注入 `NewYggTokenResolver`，使其同时接受 RS256 JWT access token。

验证顺序严格固定：

1. 必须是三段式 JWT。
2. Header 中 `alg == RS256`。
3. 使用 Provider 公钥校验 RSA-PKCS#1 v1.5 签名。
4. Claims 必须包含合法 `iss`、`sub`、`exp`、`jti`。
5. exp 允许 60 秒时钟偏差。
6. 查询 jti ledger，确认未吊销且未过期。
7. 若作为游戏加入令牌，还必须拥有 `Yggdrasil.Server.Join` scope。

```mermaid
flowchart TD
    Entry["NewYggTokenResolver"] --> Split["分割 JWT 三段"]
    Split --> AlgCheck{"alg == RS256?"}
    AlgCheck -->|否| NotJOSE["ErrNotJOSE"]
    AlgCheck -->|是| VerifySig["RSA-SHA256 签名校验"]
    VerifySig --> ParseClaims["解析 iss/sub/exp/jti/scope"]
    ParseClaims --> IssuerCheck{"iss 匹配?"}
    IssuerCheck -->|否| Invalid["ErrTokenInvalid"]
    IssuerCheck -->|是| LedgerLookup["查询 jti ledger"]
    LedgerLookup --> Revoked{"已吊销或过期?"}
    Revoked -->|是| Invalid
    Revoked -->|否| ScopeGate{"需要 Join scope?"}
    ScopeGate -->|是| CheckScope{"claims.scope 或 record.Scopes 包含?"}
    ScopeGate -->|否| Return["返回 ygg.Token"]
    CheckScope -->|是| Return
    CheckScope -->|否| Invalid
```

**图表来源**
- [jwt.go:21-154](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L154)
- [main.go:403-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L403-L416)

**章节来源**
- [jwt.go:21-154](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L154)
- [main.go:403-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L403-L416)

### Shared Client 种子与 Client Secret 验证桥接
公共 launcher 不需要 `client_secret`，而是通过 discovery 中的 `shared_client_id` 识别。Provider 启动时会调用 `SeedSharedClient`，upsert 一个 grant_types 包含 `urn:ietf:params:oauth:grant-type:device_code`、`refresh_token`、`authorization_code` 的公共客户端。

对于非公共客户端，`AuthorizeClientIDSecret` 会从 Backend 取回 `secret_hash`，并通过注入的 PHC 验证函数比对。启动器将 `auth.VerifyPHC` 注入 Storage，从而复用现有密码哈希体系。

```mermaid
sequenceDiagram
    participant M as "main.go"
    participant P as "Provider"
    participant S as "Storage"
    participant A as "auth.VerifyPHC"
    participant D as "数据库"

    M->>P: SeedSharedClient()
    P->>D: upsert oidc_clients(shared_client_id)
    M->>S: SetClientSecretVerifier(auth.VerifyPHC)
    Note over S,D: Confidential client 使用 PHC 哈希校验
```

**图表来源**
- [provider.go:84-103](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L103)
- [storage.go:206-241](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L206-L241)
- [main.go:399-403](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L399-L403)

**章节来源**
- [provider.go:84-103](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L103)
- [storage.go:206-241](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L206-L241)
- [oidc.go:40-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc.go#L40-L105)

### ProfileSource 注入 PlayerBrief
ProfileSource 是 oidc 包与 store/webapi 之间的解耦点：

- `Players(ctx, uid)` 返回该用户拥有的玩家列表。
- `User(ctx, uid)` 返回用户基本信息。
- Storage 根据 selected profile 生成 `selectedProfile` 与 `availableProfiles`。
- 这些 claims 会被合并进 id_token、access token 的 private claims，以及 userinfo。

```mermaid
flowchart TD
    Request["CreateAccessToken / GetPrivateClaimsFromRequest"] --> PID["pidFor(request)"]
    PID --> Players["ProfileSource.Players(uid)"]
    Players --> Build["构建 availableProfiles"]
    Build --> Select{"是否存在 selectedPID?"}
    Select -->|是| AddSelected["添加 selectedProfile"]
    Select -->|否| Skip["仅保留 availableProfiles"]
    AddSelected --> Claims["返回 private claims"]
    Skip --> Claims
```

**图表来源**
- [storage.go:32-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L32-L60)
- [storage.go:423-473](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L423-L473)

**章节来源**
- [storage.go:32-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L32-L60)
- [storage.go:423-473](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L423-L473)

### Backend 存储接口与数据库契约
Backend 定义了所有 OIDC 相关表的读写契约：

- `ClientRecord`：客户端 ID、secret hash、名称、redirect URIs、grant types、scopes。
- `AuthRequestRecord`：授权码 flow 的状态，含 PKCE challenge。
- `AccessTokenRecord`：jti ledger，含 user、client、scopes、selected profile、expiry、revocation。
- `RefreshTokenRecord`：不透明 refresh token，含 rotation 标志。
- `DeviceAuthRecord`：设备授权状态，含 done/denied、approved user、selected profile。

数据库实现中，`EnsureOidcClient` 使用 dialect upsert 语法，空 `SecretHash` 对应 `is_public=1`。

**章节来源**
- [backend.go:17-152](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/backend.go#L17-L152)
- [oidc.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc.go#L1-L105)

### 审计回调与“已授权应用”管理
Provider 上的 `Audit` 回调接收安全事件，例如设备审批、token 吊销。`userapi.go` 提供：

- `GET /api/v1/oidc/tokens`：按 client 聚合列出令牌记录（每个 client 取最新一条，上限 100 行），access 已过期但同 client 仍有活跃 refresh 时该行照样出现——它是「客户端维度」的清单，不是逐枚 access token 的清单。
- `POST /api/v1/oidc/tokens/revoke`：按 jti 吊销单个授权，或按 `all` 吊销所有 access 与 refresh token。
- 单个 jti 吊销会连带吊销同一 uid+client 的 refresh tokens，因为 refresh 表没有 jti 列。

**章节来源**
- [provider.go:24-62](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L24-L62)
- [userapi.go:12-110](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/userapi.go#L12-L110)

## 依赖关系分析

```mermaid
graph LR
    Main["main.go"] --> Env["config.env.go"]
    Main --> OIDC["internal/oidc/provider.go"]
    Main --> Store["internal/store/oidc.go"]
    Main --> Ygg["internal/ygg/service.go"]
    OIDC --> ZITADEL["zitadel/oidc/v3/pkg/op"]
    OIDC --> Storage["internal/oidc/storage.go"]
    OIDC --> Backend["internal/oidc/backend.go"]
    OIDC --> JWT["internal/oidc/jwt.go"]
    OIDC --> UserAPI["internal/oidc/userapi.go"]
    Storage --> Backend
    Storage --> ProfileSource["ProfileSource 注入"]
    Ygg --> JWT
    Store --> Backend
```

**图表来源**
- [main.go:367-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L367-L416)
- [env.go:26-63](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/env.go#L26-L63)
- [provider.go:24-183](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L24-L183)
- [storage.go:152-206](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L152-L206)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

**章节来源**
- [main.go:367-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L367-L416)
- [env.go:26-63](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/env.go#L26-L63)

## 性能与并发特性
- **设备授权 PID 缓存**：Storage 用进程内 map 缓存最近成功的 device state 与其 selected profile，最多保留约 64 项并按时间清理，减少高频轮询时的 profile 查询压力。
- **refresh token 轮换竞争**：`RotateRefreshToken` 通过数据库侧撤销旧行保护并发轮换；竞争失败者返回无效 refresh token，防止旧凭证继续生效。
- **jti ledger 单次校验**：JWT 解析只查一次 backend `GetAccessToken`，并在内存中完成 scope 判断。
- **发现文档转发**：Discovery 通过 httptest 转发到引擎，避免重复构造 provider。
- **设备生命周期默认值**：设备码默认 10 分钟，轮询间隔默认 5 秒，与兼容目标保持一致。

**章节来源**
- [storage.go:494-517](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L494-L517)
- [storage.go:378-422](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L422)
- [jwt.go:58-154](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L58-L154)
- [provider.go:41-82](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L41-L82)

## 配置项说明
OIDC 相关环境变量在 `KnownEnv` 中集中声明，并由启动器读取：

| 配置项 | 作用 | 说明 |
|---|---|---|
| `SKIN_OIDC_ENABLED` | 启用 OIDC 设备码免密登录 | 控制是否加载 OIDC key、Provider、Yggdrasil JWT resolver |
| `SKIN_OIDC_ISSUER` | OIDC issuer | 通常等于站点根 URL，JWT `iss` 必须与之匹配 |
| `SKIN_OIDC_SIGN_KEY` | OIDC 签名私钥 | 用于签发 RS256 JWT；未提供时使用 `LoadOrCreateKey` 行为 |
| `SKIN_OIDC_SHARED_CLIENT_ID` | discovery `shared_client_id` | 公共 launcher 使用的 client_id |
| `SKIN_REQUIRE_VERIFICATION` | 外置 Yggdrasil 登录门控 | 与 Yggdrasil service 的 require verification 配合 |
| `SKIN_LOGIN_FAIL_LIMIT` | 登录失败限制 | 与 OIDC 无关，但与整体认证体验相关 |
| `SKIN_RATE_LIMIT_AUTH` | 认证速率限制 | 影响 authenticate/refresh 等敏感路径 |

启动器关键装配位置：

- 当 `cfg.OIDCEnabled` 为真时，加载或创建 OIDC 私钥。
- 构造 Provider，注入 Database Backend、ProfileSource、Issuer、SharedClientID。
- 注入 `auth.VerifyPHC` 作为 client secret 验证器。
- 调用 `SeedSharedClient` 确保公共 launcher 存在。
- 创建 `NewYggTokenResolver` 并注入 Yggdrasil Service。

**章节来源**
- [env.go:26-63](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/env.go#L26-L63)
- [main.go:367-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L367-L416)

## 故障排查指南

### 问题一：device_code 过期
**现象**：启动器轮询 `/oauth/token` 返回设备授权错误或过期。
**原因**：
- 用户在设备码有效期内未完成 `/device.html` 或 SPA `/device` 页面的审批。
- 设备授权记录过期或被拒绝。
- 首次成功轮询后，后端对 approved 状态执行 `ConsumeDeviceAuth`，后续再读视为已消费。

**排查步骤**：
1. 检查设备码生命周期，默认 10 分钟。
2. 检查用户是否访问了 `/device.html` 或 SPA 设备页并完成批准。
3. 查看数据库中 `oidc_device_auths` 的 `done`、`denied`、`expires_at`。
4. 确认轮询间隔是否小于 Provider 配置的 `DevicePollSecs`。

**章节来源**
- [provider.go:41-82](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L41-L82)
- [storage.go:473-517](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L473-L517)

### 问题二：refresh 轮换失败
**现象**：客户端使用 refresh token 刷新时收到 invalid refresh token。
**原因**：
- 旧 refresh token 已过期或已被吊销。
- 并发轮换中另一个请求先赢得 `RotateRefreshToken`。
- 传入的 `current_refresh_token` 不存在。

**排查步骤**：
1. 确认 refresh token 是否在 30 天有效期内。
2. 检查是否发生并发刷新导致 race loser。
3. 检查数据库中 refresh token 是否已被 revoken。
4. 注意 refresh token 在数据库中存储为摘要，但调用方传值仍为原始不透明字符串。

**章节来源**
- [storage.go:378-422](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/storage.go#L378-L422)
- [oidc_refresh_digest_test.go:1-130](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc_refresh_digest_test.go#L1-L130)

### 问题三：JTI 重复或无法吊销
**现象**：吊销某个 access token 后仍能使用，或怀疑多个 token 共享同一 jti。
**原因**：
- jti 由随机 ID 生成，理论上碰撞概率极低。
- 如果吊销的是错误 jti，或者该 jti 属于其他用户，鉴权 API 会拒绝。
- 若 refresh token 轮换成功，旧 refresh token 被吊销，但旧 access token 仍可存活至过期。

**排查步骤**：
1. 使用 `/api/v1/oidc/tokens` 确认当前用户拥有的 jti。
2. 检查 `POST /api/v1/oidc/tokens/revoke` 是否传入正确 jti。
3. 检查 `oidc_access_tokens` 中对应行的 `revoked_at` 与 `expires_at`。
4. 若需要彻底退出，应使用 `all: true` 吊销所有 access 与 refresh token。

**章节来源**
- [userapi.go:61-110](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/userapi.go#L61-L110)
- [jwt.go:21-56](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/jwt.go#L21-L56)

### 问题四：OIDC 客户端未注册
**现象**：启动器使用 `shared_client_id` 发起设备码请求时报客户端未知。
**原因**：
- `SeedSharedClient` 未执行或执行失败。
- 数据库迁移未创建 `oidc_clients` 表。
- 手动删除了 shared client 记录。

**排查步骤**：
1. 检查启动日志是否输出 `oidc: enabled`。
2. 检查数据库是否存在 `oidc_clients` 表中 `client_id = shared_client_id` 的行。
3. 确认 `SKIN_OIDC_ENABLED`、`SKIN_OIDC_ISSUER`、`SKIN_OIDC_SHARED_CLIENT_ID` 配置正确。
4. 重启服务触发 `SeedSharedClient`。

**章节来源**
- [provider.go:84-103](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L84-L103)
- [main.go:399-416](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L399-L416)
- [oidc.go:40-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/oidc.go#L40-L105)

## 结论
SkinNexus 的 OIDC 设备码免密登录以 `zitadel/oidc/v3` 为内核，通过 Provider、Storage、Backend 三层解耦实现了 RFC 8628 设备授权流程，并将 RS256 JWT access token 直接复用为 Yggdrasil 游戏令牌。refresh token 采用不透明值与摘要存储，配合原子轮换机制保障长期凭证安全；jti ledger 提供精确吊销能力；ProfileSource 将玩家信息与已选角色注入 token claims；Shared Client 与 PHC 验证桥接保证了公共 launcher 与机密客户端的统一认证模型。运维侧可通过 `SKIN_OIDC_ENABLED`、`SKIN_OIDC_ISSUER`、`SKIN_OIDC_SIGN_KEY`、`SKIN_OIDC_SHARED_CLIENT_ID` 等环境变量控制功能开关与身份提供方基线。
