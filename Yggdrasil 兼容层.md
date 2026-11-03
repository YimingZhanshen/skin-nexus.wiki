# Yggdrasil 兼容层

**本文引用的文件**
- [main.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go)
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go)
- [http.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go)
- [models.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/models.go)
- [signer.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/signer.go)
- [fallback.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go)
- [clientip_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/clientip_test.go)
- [ttl_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/ttl_test.go)
- [accesslog_test.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/accesslog_test.go)
- [acceptance-yggc.ps1](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/scripts/acceptance-yggc.ps1)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与契约约束](#性能与契约约束)
8. [调试与排障指南](#调试与排障指南)
9. [结论](#结论)

## 引言
SkinNexus 的 Yggdrasil 兼容层实现 Minecraft 外置登录适配器的最小可用面：暴露 `/api/yggdrasil/**`，让使用 authlib-injector 的服务端无需修改客户端即可接入本地认证、纹理签名与加入校验。该兼容层的核心职责是“冻结协议”——响应字段、状态码和语义必须与历史实现一致；鉴权失败返回 403，找不到会话或资料返回 204，而不是把兼容性接口变成通用业务错误入口。

它同时提供以下扩展能力：
- LocalSigner 对 textures 属性做 SHA1withRSA 签名，并把公钥通过元数据文档公开。
- Mojang fallback：当本地没有 hasJoined 记录或 profile 时，在安全边界内回退到官方 sessionserver。
- TTL 双窗口：soft/hard 两种过期策略，validate/join 与 refresh 行为不同。
- 客户端 IP 处理：支持 CDN/反向代理头，按信任边界解析真实来源。
- 访问日志：authenticate、refresh、validate、join、hasJoined、profile 等流量旁路落库，不影响协议响应。

## 项目结构
Yggdrasil 相关代码集中在 `server/internal/ygg`，由 `server/cmd/skin-nexus/main.go` 组装服务、监听路由并注入配置。关键文件分工如下：

| 文件 | 职责 |
| --- | --- |
| `server/cmd/skin-nexus/main.go` | 启动程序；加载配置；构建 LocalSigner、ygg.Service、ygg.API、Mojang Fallback、访问日志与限流器；注册 `/api/yggdrasil/*` 路由。 |
| `server/internal/ygg/http.go` | HTTP 路由表、请求解析、鉴权/刷新/验证/注销、join/hasJoined/profile、批量查找、元数据文档、CORS、X-Authlib-Injector-API-Location、访问日志写入。 |
| `server/internal/ygg/service.go` | 业务逻辑：Authenticate、Refresh、Validate、Invalidate、SignOut、Join、HasJoined、Profile、TTL 双窗口、同用户名间隔限制、邮箱验证门控、玩家归属检查。 |
| `server/internal/ygg/models.go` | DTO：Property、Profile、TextureSet、AssembleTextures；保证空 textures 序列化为 `{}`，时间戳毫秒，UUID 小写 32 位十六进制。 |
| `server/internal/ygg/signer.go` | Signer 接口与 LocalSigner：从 PKCS#8 PEM 加载或生成 RSA 私钥，对 Base64 textures 值做 SHA1withRSA 签名，并输出 SubjectPublicKeyInfo PEM。 |
| `server/internal/ygg/fallback.go` | Mojang 官方 sessionserver 回退：仅对 profile/uuid 与 hasJoined 生效，严格白名单拨号、禁止重定向、4 秒超时、1 MiB 上限、JSON 合理性校验。 |
| `server/internal/ygg/clientip_test.go` | 客户端 IP 解析测试：CDN 头、XFF 最后一段、不可信直连丢弃伪造头。 |
| `server/internal/ygg/ttl_test.go` | 双 TTL 窗口、软/硬过期、refresh 恢复、零 CreatedAt 关闭模式、同用户名 gap 测试。 |
| `server/internal/ygg/accesslog_test.go` | 访问日志观测面测试：不改变 wire 响应，只检查 kind/outcome/detail。 |
| `scripts/acceptance-yggc.ps1` | yggc/OIDC 免密登录验收脚本，覆盖 X-Authlib-Injector-API-Location、discover、device_authorization、token、userinfo、validate 贯通等基线。 |

```mermaid
graph TB
    Client["Minecraft 客户端<br/>或服务端"] --> ALI["authlib-injector"]
    ALI --> API["ygg.API<br/>/api/yggdrasil/*"]
    API --> Service["ygg.Service<br/>鉴权/TTL/加入/资料"]
    Service --> Store["store.Store<br/>用户/玩家/令牌/加入会话"]
    Service --> Texture["texture.Store<br/>纹理存储"]
    API --> Fallback["Mojang Fallback<br/>sessionserver.mojang.com"]
    API --> AccessLog["accesslog.Logger<br/>访问日志"]
```

**图表来源**
- [http.go:45-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L45-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L1-L120)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L1-L60)
- [main.go:430-573](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L430-L573)

**章节来源**
- [main.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L1-L120)
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L1-L120)

## 核心组件

### HTTP 层：ygg.API
API 负责把 /api/yggdrasil 前缀映射到具体处理器，并统一处理：
- 内容类型检查：非 application/json POST 返回 200 + UnsupportedMediaType，保持旧客户端兼容。
- 无内容响应：204 表示“未找到/完成”，绝不升级为 4xx/5xx。
- 元数据文档：返回 serverName、implementationName=SkinNexus、signaturePublickey、skinDomains、feature.non_email_login，以及可选的 openid_configuration_url。
- CORS：GET 元数据允许跨域，方便联盟站点互相读取显示名。
- X-Authlib-Injector-API-Location：根据当前请求 Host 与协议推导。
- 访问日志：每个处理器调用 accessLog，附带 Kind、Outcome、Who、IP、UA、Detail。

主要端点：

| 路径 | 方法 | 用途 | 成功响应 | 失败行为 |
| --- | --- | --- | --- | --- |
| GET `/api/yggdrasil/` | GET | 元数据发现 | JSON meta + signaturePublickey + skinDomains | 正常 200 |
| POST `/api/yggdrasil/authserver/authenticate` | POST | 用户名+密码换取 token | accessToken + clientToken + availableProfiles | 403 ForbiddenOperationException、429 TooManyRequests、400 IllegalArgumentException |
| POST `/api/yggdrasil/authserver/refresh` | POST | 刷新 accessToken | 新 token + selectedProfile | 403 Invalid token、429 |
| POST `/api/yggdrasil/authserver/validate` | POST | 校验 token 是否有效 | 204 No Content | 403 Invalid token |
| POST `/api/yggdrasil/authserver/invalidate` | POST | 失效单个 token | 204 | 忽略解析错误，仍返回 204 |
| POST `/api/yggdrasil/authserver/signout` | POST | 登出并失效用户所有 token | 204 | 即使被同用户名 gap 限流也返回 204 |
| POST `/api/yggdrasil/sessionserver/session/minecraft/join` | POST | 记录加入会话 | 204 | 403 非法 token、邮件未验证、玩家不匹配、插件守卫拒绝 |
| GET `/api/yggdrasil/sessionserver/session/minecraft/hasJoined` | GET | 查询玩家是否已加入服务器 | 200 Profile 或 204 | 204 表示未找到/过期/不匹配 |
| GET `/api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}` | GET | 获取玩家资料与纹理属性 | 200 Profile 或 204 | 204 表示未知 UUID |
| POST `/api/yggdrasil/api/profiles/minecraft` | POST | 批量名称查 UUID | JSON 数组 | 超过搜索上限返回 403 |
| GET `/api/yggdrasil/api/users/profiles/minecraft/{name}` | GET | 单名称查 UUID | JSON id/name 或 204 | 204 |

**章节来源**
- [http.go:45-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L45-L120)
- [http.go:220-598](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L220-L598)

### 业务层：ygg.Service
Service 封装 Yggdrasil 协议的业务规则，包括：
- 身份鉴别：支持 email/nickname 或 legacy player name 自动绑定。
- 双 TTL 令牌窗口：soft（默认 3 天）用于 validate/join，hard（默认 7 天）用于 refresh 恢复。
- 同用户名间隔限制：默认 1 秒，防止同一用户名暴力猜测。
- 邮箱验证门控：可配置 require_verification 与 email_verify_grace_days。
- 加入校验：校验 token、玩家归属、selectedProfile、CanJoinServer、email verification。
- 资料组装：调用 texture.Store 后，用 AssembleTextures 生成 Base64 textures 属性，并按需签名。

**章节来源**
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L1-L120)
- [service.go:201-627](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L201-L627)

### 数据模型：ygg.models
- Property：name/value/signature，signature 仅在需要时序列化。
- Profile：id/name/properties，用于 hasJoined 与 profile/{uuid}。
- texturesJSON：强制空 textures 序列化为 `{}`，避免客户端把 null 当成畸形属性。
- AssembleTextures：按 SKIN/CAPE 构造 textures 值，Base64 编码，按需签名，并追加 `uploadableTextures=skin,cape` 属性（对齐 yggdrasil-connect 行为）。

**章节来源**
- [models.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/models.go#L1-L105)

### 纹理签名：LocalSigner
- 首次运行若密钥文件不存在，则生成 4096 位 RSA 私钥并以 PKCS#8 PEM 形式持久化，权限 0600。
- PublicKeyPEM 返回 SubjectPublicKeyInfo，格式必须严格，否则 authlib-injector 会直接报错。
- SignValue 对 Base64 textures value 做 SHA1withRSA，返回 Base64 签名。
- KeyFingerprint 以 SHA-256 前缀展示活跃密钥指纹，便于管理面板与审计。

**章节来源**
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/signer.go#L1-L108)

### Mojang 回退：Fallback
Fallback 仅在以下场景启用：
- 本地没有找到 hasJoined 记录。
- 本地没有找到 profile/{uuid}。

它的目标是“宁可 204，不要错误数据”。所有外部失败都折叠为 miss：
- BaseURL 固定为 https://sessionserver.mojang.com。
- 禁用重定向，CheckRedirect 返回 ErrUseLastResponse。
- DialContext 仅允许公网可达地址，拒绝环回、RFC1918、CGNAT、 unspecified。
- 单次响应最大 1 MiB。
- 响应必须能解析为带 id 和 name 的 JSON 对象。
- hasJoined 只对符合 Mojang 字符集的玩家名发起，避免把中文站名发到上游。
- unsigned=false 时带上签名，unsigned=true 时传 ?unsigned=true。

**章节来源**
- [fallback.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L1-L200)

## 架构总览

```mermaid
sequenceDiagram
    participant MC as "Minecraft 客户端"
    participant S as "游戏服务器"
    participant ALI as "authlib-injector"
    participant API as "ygg.API"
    participant SVC as "ygg.Service"
    participant STORE as "store.Store"
    participant TEX as "texture.Store"
    participant MOJ as "Mojang sessionserver"
    participant LOG as "accesslog.Logger"

    MC->>S: "连接受保护服务器"
    S->>ALI: "需要外置登录"
    ALI->>API: "POST /api/yggdrasil/authserver/authenticate"
    API->>LOG: "记录 authenticate 流量"
    API->>SVC: "Authenticate(username,password)"
    SVC->>STORE: "UserByIdentifier / VerifyPassword"
    SVC->>STORE: "PlayersByUID"
    SVC->>STORE: "SaveToken"
    SVC-->>API: "Token + Players"
    API-->>ALI: "accessToken + availableProfiles"

    ALI->>API: "POST /api/yggdrasil/sessionserver/session/minecraft/join"
    API->>SVC: "Join(accessToken, uuid, serverId, ip)"
    SVC->>STORE: "PlayerByUUID / SaveJoin(TTL 120s)"
    API-->>ALI: "204"

    S->>API: "GET /api/yggdrasil/sessionserver/session/minecraft/hasJoined?username&serverId"
    API->>SVC: "HasJoined"
    SVC->>STORE: "findLiveJoin"
    alt "本地有记录"
        SVC-->>API: "Profile"
        API-->>S: "200 Profile"
    else "本地无记录且启用回退"
        API->>MOJ: "GET /session/minecraft/hasJoined"
        alt "Mojang 确认"
            MOJ-->>API: "Profile"
            API-->>S: "200 Profile"
        else "Mojang 也未确认"
            API-->>S: "204"
        end
    end
```

**图表来源**
- [http.go:220-598](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L220-L598)
- [service.go:420-627](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L420-L627)
- [fallback.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L120-L200)

## 详细组件分析

### 鉴权链路：authenticate → join → hasJoined
```mermaid
flowchart TD
    Start(["请求进入 /api/yggdrasil"]) --> CheckCT["检查 Content-Type"]
    CheckCT -->|非 JSON| Error400["返回 400 IllegalArgumentException"]
    CheckCT -->|JSON| Route{"路由"}
    Route -->|authenticate| AuthRate["同用户名间隔 + IP 限流"]
    AuthRate --> AuthSvc["Service.Authenticate"]
    AuthSvc --> AuthOK["返回 accessToken + profiles"]
    Route -->|join| JoinParse["解析 selectedProfile"]
    JoinParse --> JoinSvc["Service.Join"]
    JoinSvc --> JoinOK["返回 204"]
    Route -->|hasJoined| HasJoinedSvc["Service.HasJoined"]
    HasJoinedSvc --> LocalHit{"本地命中?"}
    LocalHit -->|是| ReturnProfile["返回 200 Profile"]
    LocalHit -->|否| Fallback["Mojang Fallback.hasJoined"]
    Fallback --> MojangHit{"Mojang 确认?"}
    MojangHit -->|是| ReturnOfficial["返回官方 Profile"]
    MojangHit -->|否| Return204["返回 204"]
```

**图表来源**
- [http.go:220-598](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L220-L598)
- [service.go:420-627](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L420-L627)
- [fallback.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L120-L200)

#### authenticate 端点
- 先检查 Content-Type，非 JSON 直接返回 200 + UnsupportedMediaType。
- 解析 username、password、clientToken、requestUser。
- 同用户名间隔：默认 1 秒，超限时返回 403 ForbiddenOperationException，并带 Retry-After。
- 全局限流器：按 identifier 失败锁定与按 IP 滑动窗口，失败时返回 429 TooManyRequests。
- 成功后写入 accesslog OutcomeOK，失败写 OutcomeFail invalid_credentials。
- 如果 requestUser=true，返回 user.id 为 uuid5(NAMESPACE_DNS, uid)，properties 为空数组。

**章节来源**
- [http.go:220-320](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L220-L320)
- [service.go:300-420](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L300-L420)

#### refresh 端点
- 同样要求 application/json。
- 接受 SelectedProfile 的裸 UUID 或 {"id":"..."} 两种形态。
- 对 selectedProfile 做所属校验，防止持有任意 token 的用户绑定他人角色。
- refresh 会使旧 token 失效，并签发新 token。
- 失败返回 403 Invalid token。

**章节来源**
- [http.go:320-400](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L320-L400)
- [service.go:420-520](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L420-L520)

#### validate 端点
- 校验 accessToken，可选 clientToken。
- 成功返回 204，失败返回 403。
- 支持 dual-state：既接受 opaque token，也接受 OIDC JWT（由 main 注入的 resolver 决定）。

**章节来源**
- [http.go:400-440](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L400-L440)
- [service.go:520-560](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L520-L560)

#### signout 端点
- 始终返回 204。
- 如果触发了同用户名 gap 限流，直接跳过密码校验，仍返回 204，以保持“防暴力破解但不断言协议”的行为。

**章节来源**
- [http.go:440-480](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L440-L480)
- [service.go:560-600](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L560-L600)

#### join 端点
- 解析 selectedProfile，接受裸字符串或 {"id":"..."}。
- 调用 Service.Join：校验 token、玩家归属、selectedProfile、CanJoinServer、邮箱验证、插件 JoinGuard。
- 成功记录加入会话，TTL 120 秒；失败返回 403，包含 email_unverified、player_mismatch、plugin_guard、invalid_token。

**章节来源**
- [http.go:480-560](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L480-L560)
- [service.go:600-627](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L600-L627)

#### hasJoined 端点
- 若本地 store.PlayerByName 或 findLiveJoin 失败，则尝试 Fallback.hasJoined。
- 官方确认后原样返回其 JSON 体；否则返回 204。
- 访问日志区分 src=local、src=official、src=none。

**章节来源**
- [http.go:560-620](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L560-L620)
- [fallback.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L120-L200)

#### profile/{uuid} 端点
- 若本地无结果，尝试 Fallback.profile(uuid, withSig)。
- unsigned=false 时保留签名；unsigned=true 时移除 properties.signature。
- 访问日志区分 src=local、src=official、src=none。

**章节来源**
- [http.go:620-711](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L620-L711)
- [fallback.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L60-L120)

### TTL 与令牌窗口
- soft 窗口：默认 3 天，写入 ExpiresAt。soft 过期后，validate/join 拒绝，但 refresh 仍可签发替换 token。
- hard 窗口：默认 7 天，基于 CreatedAt + Hard 计算。超过 hard 后 refresh 也拒绝，必须重新登录。
- 零 CreatedAt 且 soft 过期：fail closed，不允许恢复。
- 可通过选项 ygg_token_expire_1 与 ygg_token_expire_2 热更新窗口。

```mermaid
flowchart TD
    Issue["签发令牌<br/>ExpiresAt = now + Soft"] --> Now{"当前时间"}
    Now -->|<= ExpiresAt| Valid["soft 未过期<br/>validate/join/refresh 均通过"]
    Now -->|> ExpiresAt| SoftExpired["soft 已过期"]
    SoftExpired --> Refreshable{"<= CreatedAt + Hard?"}
    Refreshable -->|是| RefreshOnly["refresh 可恢复<br/>validate/join 拒绝"]
    Refreshable -->|否| Dead["完全过期<br/>必须重新登录"]
```

**图表来源**
- [service.go:280-360](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L280-L360)
- [ttl_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/ttl_test.go#L1-L200)

**章节来源**
- [service.go:260-360](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L260-L360)
- [ttl_test.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/ttl_test.go#L1-L200)

### 客户端 IP 处理
- 可信代理（loopback/RFC1918）：取 X-Forwarded-For 最后一段，因为 nginx 会把真实 IP 追加到最后。
- 不可信直连：丢弃客户端提供的 X-Forwarded-For，只用 RemoteAddr。
- CDN 模式：优先 CF-Connecting-IP、Ali-CDN-Real-IP，再回退 X-Forwarded-For，最终回退 peer。
- 端口拆分：IPv4 去掉端口，IPv6 保留方括号形式。

**章节来源**
- [clientip_test.go:1-112](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/clientip_test.go#L1-L112)
- [main.go:201-230](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L201-L230)

### 访问日志集成
- API.SetAccess(accesslog.Logger) 后，authenticate、refresh、validate、invalidate、signout、join、hasJoined、profile 都会写入 access_logs。
- 每条记录包含 Kind、Outcome、Who、IP、UA、Detail。
- nil-safe：未安装 logger 时不会 panic。
- 主程序每 6 小时清理 90 天前的访问日志。

**章节来源**
- [http.go:1-44](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L1-L44)
- [http.go:220-711](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L220-L711)
- [accesslog_test.go:1-127](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/accesslog_test.go#L1-L127)
- [main.go:520-573](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L520-L573)

### 纹理签名与资料装配
- AssembleTextures 按 SKIN/CAPE 构造 texturesJSON，时间戳为毫秒，isPublic=true。
- 需要签名时，调用 Signer.SignValue(value)，并把 Signature 放入 property。
- 不需要签名时，HTTP 层在返回前清空 properties.signature。
- 空 textures 强制序列化为 {}，避免客户端报 malformed textures property。

**章节来源**
- [models.go:1-105](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/models.go#L1-L105)
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/signer.go#L1-L108)
- [http.go:620-711](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L620-L711)

## 依赖关系分析

```mermaid
classDiagram
    class API {
        +Handler() http.Handler
        +SetFallback(f)
        +SetAccess(l)
        -handleAuthenticate(w,r)
        -handleRefresh(w,r)
        -handleValidate(w,r)
        -handleInvalidate(w,r)
        -handleSignout(w,r)
        -handleJoin(w,r)
        -handleHasJoined(w,r)
        -handleProfile(w,r)
        -handleLookupBulk(w,r)
        -handleLookupName(w,r)
        -handleMetadata(w,r)
    }

    class Service {
        +Authenticate(ctx,u,p,ct,wp) (Token,[]Player,error)
        +Refresh(ctx,at,ct,pid) (Token,[]Player,error)
        +Validate(ctx,at,ct) error
        +Invalidate(ctx,at)
        +SignOut(ctx,u,p)
        +Join(ctx,at,uuid,sid,sip) error
        +HasJoined(ctx,name,sid,sip) (Profile,error)
        +SearchProfileMax(ctx) int
        +AuthGapAllow(ctx,user) (bool,time.Duration)
    }

    class Signer {
        <<interface>>
        +SignValue(value) string
        +PublicKeyPEM() string
        +KeyFingerprint() string
    }

    class LocalSigner {
        +NewLocalSigner(path)
        +SignValue(value) string
        +PublicKeyPEM() string
        +KeyFingerprint() string
    }

    class Fallback {
        +NewFallback(enabled)
        +profile(ctx,uuid,withSig) ([]byte,bool)
        +hasJoined(ctx,username,sid,ip) ([]byte,bool)
    }

    class Store {
        <<interface>>
        +UserByID(ctx,id) (User,error)
        +UserByIdentifier(ctx,ident) (User,error)
        +VerifyPassword(ctx,uid,pass) (bool,error)
        +PlayersByUID(ctx,uid) ([]Player,error)
        +PlayerByUUID(ctx,uuid) (Player,error)
        +PlayerByName(ctx,name) (Player,error)
        +SaveToken(ctx,t) error
        +TokenByAccess(ctx,access) (Token,error)
        +InvalidateToken(ctx,access) error
        +SaveJoin(ctx,j) error
        +JoinByTokenServer(ctx,access,sid) (JoinSession,error)
    }

    API --> Service : "调用"
    Service --> Store : "依赖"
    Service --> Signer : "纹理签名"
    LocalSigner ..|> Signer
    API --> Fallback : "可选回退"
```

**图表来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L1-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L1-L120)
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/signer.go#L1-L108)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L1-L60)

**章节来源**
- [http.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L1-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L1-L120)
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/signer.go#L1-L108)
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L1-L60)

## 性能与契约约束

### 契约冻结区
- 不能破坏响应字段与语义：204 表示未找到或完成，不是网络错误；403 表示认证失败；400 表示参数或 JSON 格式问题。
- textures 属性中空 textures 必须序列化为 `{}`，不能为 null。
- UUID 使用 32 位小写十六进制，不带短横线。
- 时间戳使用毫秒。
- must pass yggdrasil-connect 基线测试，并通过 acceptance-yggc.ps1 的 OIDC 辅助检查项，尤其是 X-Authlib-Injector-API-Location。

**章节来源**
- [models.go:1-20](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/models.go#L1-L20)
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L120-L200)
- [acceptance-yggc.ps1:1-209](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/scripts/acceptance-yggc.ps1#L1-L209)

### 限流行为
- 同用户名间隔：默认 1000ms，由 ygg_rate_limit 控制，按 username 维度隔离，共享 NAT 不受影响。
- 全局限流器：按 IP 滑动窗口与 identifier 失败锁定，由 rate_limit_auth、login_fail_limit 控制。
- 批量 profile 查询：默认最多 5 个，超过返回 403，不做静默截断。
- 令牌数量上限：默认 10，LRU 驱逐，best-effort，失败不阻塞登录。

**章节来源**
- [service.go:201-260](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L201-L260)
- [http.go:220-320](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L220-L320)
- [http.go:520-598](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L520-L598)

### Mojang fallback 性能与安全
- 每次 fallback 最多 4 秒超时，1 MiB 响应体。
- 不跟随重定向，避免边缘劫持。
- 仅拨公网地址，避免 SSRF。
- 失败一律视为 miss，不污染本地协议。

**章节来源**
- [fallback.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L1-L60)
- [fallback.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L60-L200)

## 调试与排障指南

### curl 示例
以下为典型交互顺序，请替换 BaseURL、用户名、密码、serverId 与实际 UUID。

1. 查看元数据与签名公钥：
   ```
   curl -s "$BaseURL/api/yggdrasil/" | jq .
   ```

2. 登录获取 token：
   ```
   curl -s -X POST "$BaseURL/api/yggdrasil/authserver/authenticate" \
     -H "Content-Type: application/json" \
     -d '{"username":"玩家名","password":"密码","clientToken":"自定义客户端令牌"}' | jq .
   ```

3. 校验 token：
   ```
   curl -s -X POST "$BaseURL/api/yggdrasil/authserver/validate" \
     -H "Content-Type: application/json" \
     -d '{"accessToken":"上一步返回的accessToken"}'
   ```
   成功应为 204 No Content。

4. 模拟加入服务器：
   ```
   curl -s -X POST "$BaseURL/api/yggdrasil/sessionserver/session/minecraft/join" \
     -H "Content-Type: application/json" \
     -d '{"accessToken":"accessToken","selectedProfile":"玩家UUID","serverId":"随机serverId"}'
   ```
   成功应为 204。

5. 查询是否加入：
   ```
   curl -s "$BaseURL/api/yggdrasil/sessionserver/session/minecraft/hasJoined?username=玩家名&serverId=随机serverId"
   ```
   本地存在会话返回 200 Profile；不存在时可能回退到 Mojang，再不存在返回 204。

6. 查询玩家资料：
   ```
   curl -s "$BaseURL/api/yggdrasil/sessionserver/session/minecraft/profile/$UUID"
   ```
   加上 `?unsigned=true` 可去掉 textures.signature。

### 日志查看
- 访问日志通过 adminapi 暴露，可在管理面板筛选 Yggdrasil 流量。
- 关注 Kind 为 YggAuthenticate、YggJoin、YggHasJoined、YggProfile 的记录。
- Outcome 常见值：OK、Fail、Denied、Miss。
- Detail 常包含 serverId、uuid、src=local/src=official/src=none 等上下文。
- 主程序还会定期清理 90 天前的日志行。

**章节来源**
- [accesslog_test.go:1-127](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/accesslog_test.go#L1-L127)
- [main.go:520-573](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L520-L573)

### fallback 失败排查
常见问题与定位方式：

| 现象 | 可能原因 | 排查步骤 |
| --- | --- | --- |
| hasJoined 一直返回 204 | 本地无会话，且 ygg_mojang_fallback 关闭 | 检查选项 ygg_mojang_fallback 是否为 1 或 true；查看 accesslog 中 src=none。 |
| hasJoined 返回 200 但头像异常 | 官方返回了旧资料或缓存 | 对比官方 sessionserver 返回值；确认 signed textures 是否与本地一致。 |
| profile/{uuid} 全部 fallback | 本地数据库缺少该玩家 | 检查 store.PlayerByUUID；确认是否导入过该玩家。 |
| fallback 永远 miss | 网络不可达、DNS 污染、或上游返回非 200 | 检查出站网络、防火墙、Mojang 可达性；注意 fallback 不跟随重定向。 |
| 中文用户名 never fallback | officialNameRe 过滤 | 这是预期行为：只有符合 Mojang 字符集的名字才发 upstream。 |
| 管理员面板看不到访问日志 | accesslog 未启用或已清理 | 检查 access_logs 表；确认定时清理任务是否运行。 |

**章节来源**
- [fallback.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/fallback.go#L1-L200)
- [http.go:560-711](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L560-L711)

### 其他调试技巧
- 检查 X-Authlib-Injector-API-Location：元数据 GET 应返回该头部，acceptance-yggc.ps1 会作为第 ⑩ 项检查。
- 检查 signaturePublickey：必须是合法 PEM；LocalSigner 启动时会打印 KeyFingerprint。
- 检查客户端 IP：若 behind nginx/宝塔/CDN，确保 X-Forwarded-For 或 CDN 头正确配置，否则限流会误伤整段网段。
- 检查双 TTL：若出现“登录成功但 join 失败”，可能是 soft 过期；refresh 后应恢复。
- 使用 acceptance-yggc.ps1 做端到端辅助验收，尤其验证 device_authorization、id_token、userinfo、validate 贯通。

**章节来源**
- [acceptance-yggc.ps1:1-209](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/scripts/acceptance-yggc.ps1#L1-L209)
- [clientip_test.go:1-112](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/clientip_test.go#L1-L112)
- [signer.go:1-108](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/signer.go#L1-L108)

## 结论
SkinNexus 的 Yggdrasil 兼容层以 `/api/yggdrasil/**` 暴露最小、稳定、可审计的外置登录面：authenticate/refresh/validate/signout 提供认证生命周期，join/hasJoined 提供加入校验，profile 与 textures-property 提供皮肤签名与可视化数据。它在冻结协议的前提下，通过 LocalSigner、双 TTL、客户端 IP 解析、访问日志与 Mojang fallback 补齐现代部署所需的安全性与可用性。

维护该模块时必须遵守三条铁律：
1. 不得改变冻结响应字段与语义。
2. 不得让访问日志、限流、插件钩子改变 wire 响应。
3. 不得破坏 yggdrasil-connect 与 acceptance-yggc 基线测试。

只要遵循这些约束，SkinNexus 就能作为 authlib-injector 的零改后端，继续承载 Minecraft 服务器的外置登录、皮肤与加入流程。
