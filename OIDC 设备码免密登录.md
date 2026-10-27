# OIDC 设备码免密登录

**本文引用的文件**
- [server/server/cmd/server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/server/cmd/skin-nexus/main.go)
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/oidc/jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/jwt.go)
- [server/server/internal/oidc/keyfile.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/keyfile.go)
- [server/server/internal/oidc/userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/userapi.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)
- [server/server/migrations/0003_oidc.sql](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/migrations/0003_oidc.sql)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与一致性考虑](#性能与一致性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本文面向 SkinNexus 的 OIDC 设备码免密登录能力，围绕 zitadel/oidc/v3 内核、内置 Provider、设备码 Flow、refresh 轮换、JTI ledger、JWT 与 opaque token 双态解析进行系统化说明。文档覆盖从启动器暴露 `/.well-known/openid-configuration`，到客户端 POST `/token`（device_code）、轮询获取 access_token 与 refresh_token，再到调用 Yggdrasil 完成外置登录的完整链路；同时解释 Shared Client 种子、client secret 验证桥接、ProfileSource 注入 PlayerBrief、Backend 存储接口、配置开关 `SKIN_OIDC_ENABLED`、issuer、endpoint 等关键设计点，并给出常见问题的定位思路。

## 项目结构
OIDC 设备码功能主要位于 server 子模块：
- 启动入口：`server/server/cmd/server/cmd/skin-nexus/main.go`
- OIDC 实现：`server/server/internal/oidc/*`
- 配置：`server/server/internal/config/config.go`
- 持久化：`server/server/internal/store/oidc.go`、审计日志 `server/server/internal/store/audit.go`
- 数据库迁移：`server/server/migrations/0003_oidc.sql`

```mermaid
graph TB
    A["启动器<br/>main.go"] --> B["OIDC Provider<br/>provider.go"]
    B --> C["OIDC Client<br/>client.go"]
    B --> D["OIDC Backend<br/>backend.go"]
    D --> E["OIDC Storage<br/>storage.go"]
    E --> F["Store: OIDC 表<br/>store/oidc.go"]
    E --> G["Store: 审计日志<br/>store/audit.go"]
    B --> H["JWT/JWK 处理<br/>jwt.go / keyfile.go"]
    B --> I["用户信息源<br/>userapi.go"]
    A --> J["Yggdrasil 集成<br/>ygg/*"]
```

**图示来源**
- [server/server/cmd/server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/server/cmd/skin-nexus/main.go)
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/oidc/jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/jwt.go)
- [server/server/internal/oidc/keyfile.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/keyfile.go)
- [server/server/internal/oidc/userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/userapi.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)

**章节来源**
- [server/server/cmd/server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/server/cmd/skin-nexus/main.go)
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)

## 核心组件
- **Provider 层**：基于 zitadel/oidc/v3 的 Provider，注册 OpenID Connect 元数据、端点与 device code flow。
- **Client 层**：封装对上游 OIDC Provider 的 HTTP 调用，负责 device_code 申请、刷新令牌、撤销等流程。
- **Backend 层**：实现 zitadel/oidc/v3 后端接口，提供客户端校验、授权码/设备码存储、JTI 去重、刷新令牌轮换、令牌撤销等能力。
- **Storage 层**：抽象持久化接口，由 store 包实现 OIDC 表、审计日志等存储。
- **JWT/JWK 层**：负责 JWKS 发现、公钥缓存、JWT 解析与签名相关辅助。
- **UserAPI 层**：作为 ProfileSource 的实现或注入点，将外部认证结果映射为系统内玩家信息（PlayerBrief）。
- **Store 层**：MySQL 上的 OIDC 实体表、审计日志表，以及对应读写方法。
- **配置层**：`SKIN_OIDC_ENABLED`、issuer、endpoint、Shared Client 种子、密钥文件路径等。

**章节来源**
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/oidc/jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/jwt.go)
- [server/server/internal/oidc/keyfile.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/keyfile.go)
- [server/server/internal/oidc/userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/userapi.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

## 架构总览
整体架构以 zitadel/oidc/v3 为内核，SkinNexus 在其之上实现 Provider、Backend、Storage、Client、JWT/JWK 和 UserAPI，并通过 Store 层落盘 OIDC 状态与审计日志。典型请求流如下：

```mermaid
sequenceDiagram
    participant Dev as "设备客户端"
    participant Web as "浏览器/管理前端"
    participant Server as "SkinNexus 服务"
    participant Oidc as "上游 OIDC Provider"
    participant Store as "本地存储"
    participant Ygg as "Yggdrasil 登录服务"

    Note over Web,Server: 1. 发现元数据
    Web->>Server: GET /.well-known/openid-configuration
    Server-->>Web: {issuer, endpoints, ...}

    Note over Dev,Server: 2. 设备码流程
    Dev->>Server: POST /token (grant_type=device_code)
    Server->>Oidc: 申请 device_code
    Oidc-->>Server: {device_code, user_code, expires_in, ...}
    Server-->>Dev: 返回 device_code 与用户交互提示

    Note over Dev,Server: 3. 轮询访问令牌
    loop 轮询直到成功或过期
        Dev->>Server: POST /token (grant_type=urn:ietf:params:oauth:grant-type:device_code)
        Server->>Oidc: 检查 device_code 是否已授权
        alt 已授权
            Oidc-->>Server: access_token + refresh_token
            Server->>Store: 记录 refresh_token、jti、审计日志
            Server-->>Dev: 返回令牌
        else 未授权或过期
            Oidc-->>Server: 等待或错误
            Server-->>Dev: 继续轮询或失败
        end
    end

    Note over Server,Ygg: 4. 完成外置登录
    Server->>Ygg: 使用 access_token 调用 Yggdrasil 完成登录
    Ygg-->>Server: 会话/玩家上下文
```

**图示来源**
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)

## 详细组件分析

### Provider 层：OpenID Connect 元数据与端点
- 职责：注册 issuer、`.well-known/openid-configuration`、设备码端点、刷新端点等。
- 关键点：
  - 启用开关 `SKIN_OIDC_ENABLED` 控制 Provider 是否挂载。
  - issuer 与 endpoint 通过配置注入，用于生成元数据与构建下游请求。
  - 将 Backend 实例注入 Provider，使设备码与刷新逻辑走本地实现。
  - JWT/JWK 端点暴露公钥集合，供客户端验证 ID Token。

```mermaid
flowchart TD
    Start(["启动"]) --> CheckEnabled{"SKIN_OIDC_ENABLED 是否开启？"}
    CheckEnabled -->|否| Skip["跳过 OIDC 注册"]
    CheckEnabled -->|是| Register["注册 Provider 与端点"]
    Register --> InjectBackend["注入 Backend 实现"]
    InjectBackend --> ExposeMetadata["暴露 /.well-known/openid-configuration"]
    ExposeMetadata --> Ready(["就绪"])
```

**图示来源**
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

**章节来源**
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

### Client 层：上游 OIDC 客户端
- 职责：封装对上游 OIDC Provider 的 HTTP 请求，包括：
  - 申请 device_code。
  - 轮询获取 access_token 与 refresh_token。
  - 刷新 refresh_token。
  - 撤销 token。
- 关键点：
  - 使用 issuer 与 endpoint 构建基础 URL。
  - 携带 Shared Client 种子或 client_secret 完成鉴权。
  - 超时与重试策略适配设备码轮询场景。

```mermaid
classDiagram
    class OidcClient {
        +string issuer
        +string endpoint
        +applySharedClientSeed()
        +requestDeviceCode()
        +pollAccessToken(device_code)
        +refreshToken(refresh_token)
        +revoke(token)
    }
```

**图示来源**
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

**章节来源**
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

### Backend 层：zitadel/oidc/v3 后端实现
- 职责：实现 zitadel/oidc/v3 的 Backend 接口，承载设备码与刷新令牌的核心业务逻辑。
- 关键点：
  - 客户端校验：支持 Shared Client 种子与 client_secret 两种模式。
  - 授权码/设备码存储：写入 storage，包含过期时间、状态、关联用户。
  - JTI 去重：在刷新令牌发放前检查 jti，防止重复发放。
  - 刷新令牌轮换：旧 refresh_token 失效，新 refresh_token 写入存储。
  - 令牌撤销：删除或标记 refresh_token，写审计日志。

```mermaid
classDiagram
    class Backend {
        +ValidateClient(client_id, client_secret)
        +CreateAuthorizationCode(...)
        +GetAuthorizationCode(code)
        +DeleteAuthorizationCode(code)
        +CreateDeviceCode(...)
        +GetDeviceCode(device_code)
        +RefreshToken(refresh_token, client_id)
        +RevokeToken(token)
    }
    Backend --> Storage : "读写 OIDC 状态"
```

**图示来源**
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)

**章节来源**
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)

### Storage 层：OIDC 持久化接口
- 职责：定义 OIDC 相关数据的增删改查接口，并由 store 包实现。
- 关键点：
  - Refresh token 条目：含 refresh_token、jti、client_id、scope、expires_at 等。
  - Device code 条目：含 device_code、user_code、expires_at、state 等。
  - Audit 日志：记录认证事件、操作主体、结果、时间戳。
  - 并发安全：通过唯一索引与事务保证去重与一致性。

```mermaid
erDiagram
  REFRESH_TOKENS {
    string refresh_token PK
    string jti UK
    string client_id
    string scope
    timestamp expires_at
    timestamp created_at
  }

  DEVICE_CODES {
    string device_code PK
    string user_code
    timestamp expires_at
    text state
    timestamp created_at
  }

  AUDIT_LOGS {
    uuid id PK
    string actor
    string action
    text detail
    timestamp created_at
  }

  REFRESH_TOKENS ||--o{ AUDIT_LOGS : "审计记录"
  DEVICE_CODES ||--o{ AUDIT_LOGS : "审计记录"
```

**图示来源**
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)
- [server/server/migrations/0003_oidc.sql](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/migrations/0003_oidc.sql)

**章节来源**
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)
- [server/server/migrations/0003_oidc.sql](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/migrations/0003_oidc.sql)

### JWT/JWK 层：公钥发现与令牌解析
- 职责：
  - 发现并缓存上游 JWKS。
  - 根据 kid 选择正确公钥解析 JWT。
  - 支持 opaque token 与 JWT 双态解析：当上游返回 opaque token 时，按 opaque 语义处理；当返回 JWT 时，进行签名与声明校验。
- 关键点：
  - JWKS 缓存降低网络开销。
  - kid 不匹配或过期时的回退策略。
  - 对 aud、iss、exp、sub、nonce 等声明的校验。

```mermaid
flowchart TD
    Start(["接收令牌"]) --> Detect{"是否为 JWT？"}
    Detect -->|是| ParseJWT["解析 JWT 声明"]
    ParseJWT --> Validate["校验 iss/aud/exp/sub/nb/jti"]
    Detect -->|否| HandleOpaque["按 opaque token 处理"]
    Validate --> Success(["认证成功"])
    HandleOpaque --> Success
```

**图示来源**
- [server/server/internal/oidc/jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/jwt.go)
- [server/server/internal/oidc/keyfile.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/keyfile.go)

**章节来源**
- [server/server/internal/oidc/jwt.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/jwt.go)
- [server/server/internal/oidc/keyfile.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/keyfile.go)

### UserAPI 层：ProfileSource 与玩家信息注入
- 职责：将 OIDC 认证结果映射为系统内的玩家身份，注入 PlayerBrief。
- 关键点：
  - 从 ID Token 或 userinfo 中取用户名、UUID、头像等信息。
  - 若上游返回 opaque token，则通过额外接口或缓存补齐玩家信息。
  - 与 Yggdrasil 集成：完成外置登录后，将会话与玩家信息绑定。

```mermaid
classDiagram
    class ProfileSource {
        +Resolve(userinfo) PlayerBrief
    }
    class UserAPI {
        +MapToPlayerBrief(id_token_or_userinfo)
        +InjectIntoSession(playerBrief)
    }
    ProfileSource <|-- UserAPI : "实现"
```

**图示来源**
- [server/server/internal/oidc/userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/userapi.go)

**章节来源**
- [server/server/internal/oidc/userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/userapi.go)

### 启动器与路由
- 启动器负责：
  - 加载配置（包括 `SKIN_OIDC_ENABLED`、issuer、endpoint、Shared Client 种子、密钥文件路径）。
  - 初始化 Provider、Backend、Storage、Client、JWT/JWK 与 UserAPI。
  - 挂载 `/.well-known/openid-configuration`、`/token`、`/keys` 等端点。
- 与 Yggdrasil 的集成通常在认证成功后触发，使用 access_token 调用 Yggdrasil 完成登录并建立会话。

```mermaid
sequenceDiagram
    participant Main as "main.go"
    participant Config as "config.go"
    participant Provider as "provider.go"
    participant Backend as "backend.go"
    participant Store as "store/oidc.go"
    participant Ygg as "ygg/*"

    Main->>Config: 读取 SKIN_OIDC_ENABLED/issuer/endpoint
    Main->>Provider: 初始化并注册端点
    Provider->>Backend: 注入 Backend 实现
    Backend->>Store: 初始化存储连接
    Main->>Ygg: 认证成功后调用 Yggdrasil 登录
```

**图示来源**
- [server/server/cmd/server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/server/cmd/skin-nexus/main.go)
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)

**章节来源**
- [server/server/cmd/server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/server/cmd/skin-nexus/main.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

## 依赖关系分析
- Provider 依赖 Backend、Client、JWT/JWK、UserAPI。
- Backend 依赖 Storage。
- Storage 依赖 Store 层的 OIDC 与审计日志。
- 启动器依赖配置与所有上述组件。

```mermaid
graph LR
    Provider["Provider"] --> Backend["Backend"]
    Provider --> Client["Client"]
    Provider --> JWT["JWT/JWK"]
    Provider --> UserAPI["UserAPI"]
    Backend --> Storage["Storage"]
    Storage --> StoreOIDC["Store OIDC"]
    Storage --> StoreAudit["Store Audit"]
    Main["main.go"] --> Provider
    Main --> Config["config.go"]
```

**图示来源**
- [server/server/cmd/server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/server/cmd/skin-nexus/main.go)
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

**章节来源**
- [server/server/internal/oidc/provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/provider.go)
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)

## 性能与一致性考虑
- JWKS 缓存：减少频繁网络请求，提高 JWT 解析性能。
- 刷新令牌轮换：每次刷新产生新的 refresh_token 与 jti，避免旧令牌重用，提升安全性。
- JTI 去重：在并发刷新场景中，通过唯一约束与事务确保同一刷新请求只发放一次。
- 设备码过期：服务端应维护 expires_at 字段，轮询时及时拒绝过期请求。
- 审计日志：记录认证事件与操作，便于追踪问题与合规审计。

[本节为通用指导，不涉及具体文件]

## 故障排查指南

### device_code 过期
- 现象：轮询 `/token` 时返回错误或提示等待。
- 排查要点：
  - 检查设备码是否超过 expires_in。
  - 确认用户是否已在设备上完成授权。
  - 查看设备码存储条目是否存在且未过期。
- 相关实现位置：
  - 设备码创建与查询：`server/server/internal/oidc/backend.go`、`server/server/internal/oidc/storage.go`
  - 设备码存储结构：`server/server/internal/store/oidc.go`
  - 迁移脚本：`server/server/migrations/0003_oidc.sql`

**章节来源**
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/migrations/0003_oidc.sql](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/migrations/0003_oidc.sql)

### refresh 轮换失败
- 现象：刷新令牌后仍被拒绝或旧令牌仍可复用。
- 排查要点：
  - 确认刷新请求是否正确携带新 refresh_token。
  - 检查 jti 是否重复，是否存在并发刷新导致重复发放。
  - 查看审计日志是否有刷新失败的记录。
- 相关实现位置：
  - 刷新逻辑与轮换：`server/server/internal/oidc/backend.go`
  - 刷新令牌存储与去重：`server/server/internal/oidc/storage.go`、`server/server/internal/store/oidc.go`
  - 审计日志写入：`server/server/internal/store/audit.go`

**章节来源**
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/oidc/storage.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/storage.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)

### JTI 重复
- 现象：并发刷新或异常重试导致同一刷新请求被多次处理。
- 排查要点：
  - 检查 refresh_tokens 表中 jti 的唯一约束是否生效。
  - 确认事务边界是否正确包裹了“检查+插入”逻辑。
  - 审计日志是否记录了重复尝试。
- 相关实现位置：
  - 去重逻辑：`server/server/internal/oidc/backend.go`
  - 存储结构与约束：`server/server/internal/store/oidc.go`
  - 审计日志：`server/server/internal/store/audit.go`

**章节来源**
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/store/oidc.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/oidc.go)
- [server/server/internal/store/audit.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/audit.go)

### OIDC 客户端未注册
- 现象：POST `/token` 时报客户端不存在或无效。
- 排查要点：
  - 确认上游 OIDC Provider 是否已注册该 client_id。
  - 检查 Shared Client 种子或 client_secret 是否配置正确。
  - 查看 provider 的客户端校验逻辑。
- 相关实现位置：
  - 客户端校验：`server/server/internal/oidc/backend.go`
  - Shared Client 种子与 endpoint 配置：`server/server/internal/config/config.go`
  - 上游客户端调用：`server/server/internal/oidc/client.go`

**章节来源**
- [server/server/internal/oidc/backend.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/backend.go)
- [server/server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/config/config.go)
- [server/server/internal/oidc/client.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/oidc/client.go)

## 结论
SkinNexus 的 OIDC 设备码免密登录以 zitadel/oidc/v3 为核心，通过 Provider、Backend、Storage、Client、JWT/JWK 与 UserAPI 分层实现，配合 store 层与迁移脚本完成持久化。设备码流程清晰、refresh 轮换与 JTI 去重保障了安全性与一致性，JWT 与 opaque token 的双态解析增强了兼容性。合理配置 `SKIN_OIDC_ENABLED`、issuer、endpoint 与 Shared Client 种子，结合审计日志与错误排查清单，可快速定位常见问题并稳定运行。
