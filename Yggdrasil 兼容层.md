# Yggdrasil 兼容层

**本文引用的文件**
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go)
- [http.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go)
- [signer.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go)
- [models.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/models.go)
- [fallback.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go)
- [acceptance-yggc.ps1](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/scripts/acceptance-yggc.ps1)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与容量特性](#性能与容量特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
SkinNexus 的 Yggdrasil 兼容层位于 `server/internal/ygg`，其职责是向 Minecraft 外置登录生态提供一个协议兼容的认证与皮肤服务。它通过 `/api/yggdrasil/**` 暴露 Yggdrasil 旧版接口，使使用 authlib-injector 的游戏客户端和服务器能够“零改”接入 SkinNexus 账号、皮肤与加入会话体系。

该兼容层承担以下关键责任：
- 实现 `authserver/authenticate`、`refresh`、`validate`、`invalidate`、`signout` 等认证端点。
- 实现 `sessionserver/session/minecraft/join`、`hasJoined` 等加入与会话查询端点。
- 提供玩家资料与批量查询端点：`profile/{uuid}`、`api/profiles/minecraft`、`api/users/profiles/minecraft/{name}`。
- 对 textures 属性进行本地 RSA 签名；当本地没有对应玩家或加入记录时，可回退到 Mojang 官方 sessionserver。
- 维护 join 会话 TTL（默认 120 秒）、双窗口 token 过期策略、同一用户名最小间隔限流、IP 滑动窗口限流。
- 将 authenticate/refresh/validate/join/hasJoined/profile 等请求写入访问日志，供管理面板查看。
- 冻结响应字段与语义：错误码、状态码、空响应、textures 序列化形状必须与历史行为一致，并通过 yggdrasil-connect 基线测试。

## 项目结构
Yggdrasil 兼容层集中在 Go 包 `ygg` 中，按职责拆分为：
- HTTP 路由与鉴权前置处理：`http.go`
- 业务逻辑与服务对象：`service.go`
- 纹理签名接口与本地实现：`signer.go`
- DTO、textures 组装与序列化约束：`models.go`
- Mojang fallback 外部调用：`fallback.go`
- 验收脚本（OIDC / Yggdrasil 贯通）：`scripts/acceptance-yggc.ps1`

```mermaid
graph TB
    Client["Minecraft 客户端<br/>或 authlib-injector 服务器"] --> Router["HTTP 路由<br/>/api/yggdrasil/*"]
    Router --> AuthServer["认证处理器<br/>authenticate/refresh/validate/invalidate/signout"]
    Router --> SessionServer["会话处理器<br/>join/hasJoined/profile"]
    AuthServer --> Service["ygg.Service"]
    SessionServer --> Service
    Service --> Store["存储端口<br/>store.player_brief / store.usersbrief / store.join"]
    Service --> Signer["纹理签名接口<br/>LocalSigner"]
    SessionServer --> Fallback["Mojang 回退<br/>sessionserver.mojang.com"]
    Router --> AccessLog["访问日志<br/>accesslog.Logger"]
```

**图表来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L1-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L1-L120)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L1-L60)
- [signer.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L1-L40)

**章节来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L1-L120)

## 核心组件
- **Service**：封装 Yggdrasil 认证、刷新、验证、加入、查询、TTL、令牌窗口、邮箱校验门控、限流参数解析等核心逻辑。
- **API**：挂载 `/api/yggdrasil` 下的所有 HTTP 端点，负责 JSON 内容类型检查、状态码映射、访问日志、Mojang fallback、无内容响应。
- **Signer 接口与 LocalSigner**：定义 textures property 签名契约；Phase 1 使用本地 RSA 私钥生成签名，并对外暴露公钥 PEM。
- **Models**：定义 Profile、Property、TextureSet、texturesJSON 等数据结构，保证 textures 为空时序列化为 `{}`，而非 null。
- **Fallback**：在本地 miss 时调用 Mojang 官方 sessionserver，但严格限制目标主机、重定向、地址族、响应大小与 JSON 合法性。

**章节来源**
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L1-L120)
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L1-L120)
- [signer.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L1-L40)
- [models.go:1-35](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/models.go#L1-L35)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L1-L60)

## 架构总览
Yggdrasil 兼容层作为中间适配层，既不对上游游戏客户端暴露内部实现，也不直接绑定具体数据库表。它通过抽象 `Store`、`Signer`、`ratelimit.Limiter`、`accesslog.Logger` 等端口，把协议契约与实现细节解耦。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Router as "HTTP 路由"
    participant Limiter as "限流器"
    participant Service as "ygg.Service"
    participant Store as "存储层"
    participant Signer as "LocalSigner"
    participant Fallback as "Mojang 回退"
    participant Log as "访问日志"

    Client->>Router: "POST /api/yggdrasil/authserver/authenticate"
    Router->>Limiter: "按 IP 与用户名限流"
    alt 被限流
        Router-->>Client: "429 或 403 ForbiddenOperationException"
    else 通过限流
        Router->>Service: "Authenticate(username, password)"
        Service->>Store: "查询用户与玩家"
        Store-->>Service: "User / Player"
        Service->>Store: "保存 Token"
        Service->>Signer: "可选：纹理签名"
        Service->>Log: "记录成功或失败"
        Router-->>Client: "token + availableProfiles"
    end
```

**图表来源**
- [http.go:210-290](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L210-L290)
- [service.go:420-520](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L420-L520)
- [signer.go:60-108](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L60-L108)
- [models.go:60-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/models.go#L60-L105)

**章节来源**
- [http.go:210-290](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L210-L290)
- [service.go:420-520](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L420-L520)

## 详细组件分析

### HTTP 路由与端点契约
`API.Handler()` 注册以下路径：
- `GET /api/yggdrasil/`：返回元数据，包含 `serverName`、`implementationName`、`implementationVersion`、`signaturePublickey`、`skinDomains`、`feature.non_email_login` 以及可选 OIDC discovery URL。同时设置 `X-Authlib-Injector-API-Location` 与 CORS 头。
- `POST /api/yggdrasil/authserver/authenticate`：用户名密码登录。
- `POST /api/yggdrasil/authserver/refresh`：刷新 access token。
- `POST /api/yggdrasil/authserver/validate`：验证 token 是否有效。
- `POST /api/yggdrasil/authserver/invalidate`：撤销一个 token。
- `POST /api/yggdrasil/authserver/signout`：注销全部用户 token。
- `POST /api/yggdrasil/sessionserver/session/minecraft/join`：记录加入会话。
- `GET /api/yggdrasil/sessionserver/session/minecraft/hasJoined`：查询是否已加入。
- `GET /api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}`：获取玩家资料。
- `POST /api/yggdrasil/api/profiles/minecraft`：批量按名称查资料。
- `GET /api/yggdrasil/api/users/profiles/minecraft/{name}`：按名称查资料。

所有 POST 端点要求 `Content-Type: application/json`；非 JSON 请求返回 200 加错误体，而不是直接 4xx，以保持 legacy 兼容性。

**章节来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)
- [http.go:120-210](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L120-L210)

### authenticate：认证、限流与访问日志
`handleAuthenticate` 的处理顺序为：
1. 检查 `Content-Type`。
2. 解码 JSON。
3. 计算用户名键 `id:` + 小写 trimmed username。
4. 执行 same-username gap 限流：未通过则返回 403 `ForbiddenOperationException`，并设置 `Retry-After`。
5. 若启用 `Limiter`：
   - 检查用户名失败锁定；命中返回 429 `TooManyRequests`。
   - 检查 IP 滑动窗口；命中返回 429 `TooManyRequests`。
6. 调用 `Service.Authenticate`。
7. 失败时记录 `invalid_credentials`，成功时记录 `clientToken`。
8. 返回 `accessToken`、`clientToken`、`availableProfiles`，可选 `selectedProfile` 与 `user`。

鉴权行为要点：
- 用户名标识符支持“邮箱/昵称”，也支持“玩家名自动反向绑定到拥有者用户”。
- `authenticate` 不区分失败原因：凭据错误与邮箱未验证都统一成 `Invalid credentials. Invalid username or password.`（403）；`Email not verified` 只出现在 join 校验面。
- 被封禁或不可加入服务器的用户返回 `Invalid credentials`。
- 密码校验失败统一映射为 `ForbiddenOperationException`。

**章节来源**
- [http.go:210-290](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L210-L290)
- [service.go:420-520](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L420-L520)

### refresh：令牌刷新与选角保护
`handleRefresh` 主要职责：
- 校验 JSON。
- 对 IP 做滑动窗口限流。
- 解析 `selectedProfile`，支持 bare UUID 字符串与 `{id: uuid}` 两种格式。
- 调用 `Service.Refresh`。
- 失败返回 `Invalid token`。
- 成功返回新 token 与玩家列表。

`Service.Refresh` 会检查：
- token 是否仍处可刷新窗口。
- clientToken 一致性（除非为空）。
- selectedPID 必须属于当前 token 持有者。
- 刷新成功后失效旧 token，符合历史语义。

**章节来源**
- [http.go:290-360](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L290-L360)
- [service.go:520-600](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L520-L600)

### validate、invalidate、signout：状态与幂等
- `validate`：只要 access token 存在、未失效、未过期即可返回 204；否则返回 403。
- `invalidate`：总是返回 204，无论 token 是否存在。
- `signout`：先做 same-username gap 检查；通过后校验密码并撤销用户全部 token；即使跳过密码检查也返回 204。

这保证了“删除类”端点不会因限流或后端异常改变 wire 语义。

**章节来源**
- [http.go:360-440](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L360-L440)
- [service.go:600-660](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L600-L660)

### join：加入会话与玩家匹配
`handleJoin` 接受 `accessToken`、`selectedProfile`、`serverId`。它会：
1. 解析 `selectedProfile`，支持 bare UUID 与 `{id}`。
2. 调用 `Service.Join`，传入当前请求的客户端 IP。
3. 根据错误区分：
   - 邮箱未验证：403 `Email not verified`。
   - 玩家不匹配：403 `the selected profile is not owned by this access token`。
   - 插件守卫拒绝：403 `ForbiddenOperationException`，消息来自插件。
   - 其他错误：403 `Invalid token`。
   - 成功：204。

`Service.Join` 的核心判断包括：
- token 有效且未过期。
- 用户未被邮箱校验门控阻止。
- 玩家 UUID 属于 token 持有者。
- 如果 token 指定了 `SelectedPID`，则必须匹配该玩家。
- 可选插件守卫 `JoinGuard` 可拒绝加入。
- 成功时写入 join 会话，TTL 默认 120 秒。

**章节来源**
- [http.go:440-520](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L440-L520)
- [service.go:660-735](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L660-L735)

### hasJoined：本地会话与 Mojang 回退
`handleHasJoined` 先查本地 join 会话；若不存在，再调用 `Fallback.hasJoined` 查询 Mojang。只有 Mojang 确认时才返回官方 profile；否则返回 204。

回退行为：
- 仅在 `ygg_mojang_fallback` 开关开启时生效。
- 用户名必须匹配 Mojang 字符集。
- serverId 长度受限。
- ip 参数只有在能解析为 IP 时才附加。
- 所有失败都视为“无回退”，保持 204 语义。

**章节来源**
- [http.go:520-599](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L520-L599)
- [fallback.go:120-180](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L120-L180)

### profile：资料查询与签名剥离
`handleProfile`：
- 从路径取 UUID。
- 根据 `unsigned=false` 决定是否保留 textures signature。
- 先查本地；本地 miss 时尝试 Mojang 回退。
- 本地成功时，如果 `unsigned=true`，会清空 properties 中的 signature 字段。
- 本地 miss 且回退 miss：返回 204。

**章节来源**
- [http.go:599-744](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L599-L744)
- [fallback.go:80-140](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L80-L140)

### 批量资料与名称查询
- `POST /api/yggdrasil/api/profiles/minecraft`：接收名称数组，先去重，再检查数量上限（默认 5），然后批量返回 `{id, name}`。
- `GET /api/yggdrasil/api/users/profiles/minecraft/{name}`：返回单个玩家 `{id, name}`，未知返回 204。

**章节来源**
- [http.go:599-744](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L599-L744)
- [service.go:280-340](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L280-L340)

### LocalSigner 纹理签名
`LocalSigner` 的职责：
- 从 PKCS#8 PEM 私钥文件加载私钥；若文件不存在则生成 4096 位 RSA 私钥并持久化，权限为 `0600`。
- 对 Base64 编码的 textures value 执行 SHA1 with RSA PKCS#1 v1.5 签名。
- 对外暴露 X.509 SubjectPublicKeyInfo PEM，用于元数据的 `signaturePublickey`。
- 计算公钥 DER 的 SHA-256 前缀作为指纹，用于管理界面和审计。

```mermaid
flowchart TD
    Start["开始：组装 textures JSON"] --> Encode["Base64 编码 textures value"]
    Encode --> Sign{"需要签名？"}
    Sign -->|否| BuildProps["构建 textures 与 uploadableTextures 属性"]
    Sign -->|是| Hash["SHA1 摘要"]
    Hash --> RSA["RSA-SHA1 签名"]
    RSA --> Attach["将签名附加到 textures 属性"]
    Attach --> BuildProps
    BuildProps --> Return["返回 Property 列表"]
```

**图表来源**
- [models.go:60-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/models.go#L60-L105)
- [signer.go:60-108](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L60-L108)

**章节来源**
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L1-L108)
- [models.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/models.go#L1-L105)

### TTL 与客户端 IP 处理
- Join 会话 TTL：默认 120 秒，由 `DefaultJoinTTL` 控制。
- Token 双窗口：
  - Soft 窗口：默认 72 小时，写入 `ExpiresAt`；过期后仍可 refresh。
  - Hard 窗口：默认 7 天，基于 `CreatedAt + hard window`；超过后 refresh 也被拒绝。
- 客户端 IP：
  - `clientIP` 用于 join 会话的 IP 匹配。
  - `sameIP` 比较两个 IP 字符串时，优先用 `net.ParseIP` 做数值比较，避免 IPv6 文本差异导致误判。
  - Mojang fallback 只允许公网 IP 出站连接。

**章节来源**
- [service.go:340-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L340-L420)
- [service.go:700-735](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L700-L735)
- [fallback.go:200-245](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L200-L245)

### 访问日志集成
每个处理器通过 `accessLog` 记录：
- 请求类型：`YggAuthenticate`、`YggRefresh`、`YggValidate`、`YggJoin`、`YggHasJoined`、`YggProfile`。
- 结果：`OutcomeOK`、`OutcomeFail`、`OutcomeDenied`、`OutcomeMiss`。
- Who：用户名或 UUID。
- Detail：失败原因、来源、serverId、UUID 等。
- IP 与 User-Agent 由 `accessLog` 自动填充。

访问日志是 best-effort，不能影响 wire 响应。

**章节来源**
- [http.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L1-L60)
- [http.go:210-290](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L210-L290)
- [http.go:440-599](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L440-L599)

## 依赖关系分析
Yggdrasil 兼容层的依赖呈分层结构：
- HTTP 层依赖 `Service`、`Fallback`、`accesslog.Logger`。
- `Service` 依赖 `Store`、`Signer`、`ratelimit.Limiter`、插件钩子。
- `LocalSigner` 仅依赖标准库加密能力。
- `Fallback` 依赖受控的 `http.Client` 与公网拨号器。

```mermaid
classDiagram
    class API {
        +Handler() http.Handler
        +SetFallback(f)
        +SetAccess(l)
    }
    class Service {
        +Authenticate(...)
        +Refresh(...)
        +Validate(...)
        +Invalidate(...)
        +SignOut(...)
        +Join(...)
        +HasJoined(...)
        +SearchProfileMax(ctx) int
    }
    class Signer {
        <<interface>>
        +SignValue(value) string
        +PublicKeyPEM() string
        +KeyFingerprint() string
    }
    class LocalSigner {
        -key
        -publicPEM
        -fp
    }
    class Fallback {
        +profile(ctx, uuid, withSig)
        +hasJoined(ctx, username, serverID, ip)
    }
    class Store {
        <<interface>>
        +PlayerByName(...)
        +PlayerByUUID(...)
        +SaveJoin(...)
        +TokenByAccess(...)
    }
    class Limiters {
        <<interface>>
        +Allow(key) bool
        +Locked(key) bool
        +Fail(key)
        +Succeed(key)
    }

    API --> Service : "调用"
    API --> Fallback : "回退"
    Service --> Store : "读取玩家/令牌"
    Service --> Signer : "签名 textures"
    LocalSigner ..|> Signer : "实现"
    Service --> Limiters : "限流"
```

**图表来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L1-L120)
- [signer.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L1-L40)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L1-L60)

**章节来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L1-L120)
- [signer.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L1-L40)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L1-L60)

## 性能与容量特性
- **Same-username gap 限流**：默认 1 秒间隔，按用户名维护最近时间，超过阈值或 1 小时自动清理，防止内存无限增长。
- **IP 滑动窗口限流**：针对 authenticate 与 refresh，防止暴力破解与资源耗尽。
- **Token 数量上限**：通过 `TokenPruner` 接口对单用户存活 token 做 LRU 裁剪，失败不影响主流程。
- **搜索上限**：批量 profile 查询默认最多 5 个，超限返回 `ForbiddenOperationException`，不做静默截断。
- **Mojang fallback 超时**：硬限制 4 秒，最大响应体 1 MiB，禁止重定向，只连公网地址。
- **Join TTL**：120 秒，与历史部署保持一致。
- **Token 双窗口**：Soft 72 小时、Hard 7 天，兼顾可恢复性与长期安全。

[本节为通用性能讨论，不直接分析具体代码行]

## 故障排查指南

### 常用 curl 调试示例
以下为概念性示例，实际命令需替换域名、用户名、密码、serverId 与 UUID：

- 获取元数据：
  ```
  curl -sS https://your-domain/api/yggdrasil/ | jq .
  ```
  重点检查：
  - `meta.implementationName` 是否为 SkinNexus。
  - `signaturePublickey` 是否存在。
  - `feature.non_email_login` 是否为 true。
  - `X-Authlib-Injector-API-Location` 是否存在。

- 登录：
  ```
  curl -sS -X POST https://your-domain/api/yggdrasil/authserver/authenticate \
    -H "Content-Type: application/json" \
    -d '{"username":"玩家名","password":"密码","clientToken":"","requestUser":false}'
  ```
  常见错误：
  - `ForbiddenOperationException: Invalid credentials`：用户名或密码错误。
  - `ForbiddenOperationException: Email not verified`：邮箱未验证且站点开启了校验门控。
  - `TooManyRequests`：IP 或用户名被限流。
  - `ForbiddenOperationException: Too many requests...`：same-username gap 被触发。

- 验证 token：
  ```
  curl -sS -o /dev/null -w "%{http_code}\n" \
    -X POST https://your-domain/api/yggdrasil/authserver/validate \
    -H "Content-Type: application/json" \
    -d '{"accessToken":"令牌","clientToken":""}'
  ```
  期望 204；403 表示 token 无效。

- 加入服务器：
  ```
  curl -sS -o /dev/null -w "%{http_code}\n" \
    -X POST https://your-domain/api/yggdrasil/sessionserver/session/minecraft/join \
    -H "Content-Type: application/json" \
    -d '{"accessToken":"令牌","selectedProfile":"UUID","serverId":"serverId"}'
  ```
  期望 204；403 可能来自 token 无效、邮箱未验证、玩家不匹配或插件守卫拒绝。

- 查询是否加入：
  ```
  curl -sS "https://your-domain/api/yggdrasil/sessionserver/session/minecraft/hasJoined?username=玩家名&serverId=serverId"
  ```
  有记录返回 JSON；无记录返回空体 204。

- 查询玩家资料：
  ```
  curl -sS "https://your-domain/api/yggdrasil/sessionserver/session/minecraft/profile/UUID?unsigned=true"
  ```
  本地 miss 且开启 fallback 时，可能返回 Mojang 原始响应。

**章节来源**
- [http.go:210-290](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L210-L290)
- [http.go:440-599](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L440-L599)

### 日志查看
建议关注以下日志关键字：
- `YggAuthenticate`：登录请求结果。
- `YggRefresh`：刷新请求结果。
- `YggJoin`：加入请求结果，特别关注 `player_mismatch`、`email_unverified`、`plugin_guard`。
- `YggHasJoined`：hasJoined 来源，关注 `src=local`、`src=official`、`src=none`。
- `YggProfile`：资料查询来源，关注 `src=local`、`src=official`、`src=none`。

在管理面板的访问日志页面中，可按 Kind、Who、Detail 筛选，快速定位问题请求。

**章节来源**
- [http.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L1-L60)
- [http.go:210-290](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L210-L290)
- [http.go:440-599](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L440-L599)

### Mojang fallback 失败排查
当 `profile` 或 `hasJoined` 返回 204 而预期有结果时：
1. 确认 `ygg_mojang_fallback` 开关已启用。
2. 检查 `src=official` 是否出现；若只有 `src=none`，说明回退未生效或被判定为 miss。
3. 检查用户名是否符合 Mojang 合法字符集；中文或非常规字符不会触发回退。
4. 检查网络出口是否能访问 `https://sessionserver.mojang.com`。
5. 检查响应是否被代理或防火墙改写为非 JSON。
6. 观察 fallback 日志中是否有“非公网地址拒绝”或“无公网地址”错误。

**章节来源**
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L1-L60)
- [fallback.go:80-180](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L80-L180)
- [fallback.go:200-245](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/fallback.go#L200-L245)

### 纹理签名异常排查
如果客户端提示 textures 签名无效：
1. 确认服务端使用了 `LocalSigner` 或正确的 Signer 实现。
2. 检查 `signaturePublickey` 是否与本地私钥对应。
3. 检查 textures value 是否经过 Base64 编码。
4. 检查签名算法是否为 SHA1 with RSA PKCS#1 v1.5。
5. 确认 metadata 中 `feature.non_email_login` 与 `X-Authlib-Injector-API-Location` 正常返回。

**章节来源**
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/signer.go#L1-L108)
- [models.go:60-105](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/models.go#L60-L105)
- [http.go:120-210](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L120-L210)

## 结论
SkinNexus 的 Yggdrasil 兼容层是一个面向历史协议的稳定适配层。它以 `Service` 为核心，以 `http.go` 为边界，通过 `Store`、`Signer`、`ratelimit.Limiter`、`accesslog.Logger` 和 `Fallback` 组合出完整的认证、资料、纹理与加入会话能力。

其设计重点在于：
- **契约冻结**：响应字段、状态码、空体、textures 序列化、错误消息形状必须兼容历史客户端。
- **渐进增强**：在不破坏 wire 的前提下引入限流、访问日志、Mojang fallback、插件钩子。
- **安全兜底**：Mojang 回退严格限制目标、重定向、地址族与响应大小；签名与 UUID/IP 规范化确保输入不被放大为攻击面。
- **可观测性**：每个关键操作都有访问日志，便于管理面板与运维排查。

对于部署者，最重要的保障方式是运行 yggdrasil-connect 基线测试，并结合 `scripts/acceptance-yggc.ps1` 完成端到端验收。任何修改都应优先通过协议兼容测试，而不是仅凭功能用例通过。

[本节为总结性内容，不直接分析具体代码行]
