# API 参考

**本文引用的文件**
- [main.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go)
- [security_headers.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/security_headers.go)
- [webapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go)
- [profile.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/profile.go)
- [closet.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/closet.go)
- [skinlib.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/skinlib.go)
- [union_user.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/union_user.go)
- [setup.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/setup.go)
- [password.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/password.go)
- [adminapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go)
- [usermgmt.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/usermgmt.go)
- [playermgmt.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/playermgmt.go)
- [settings.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/settings.go)
- [invitation.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/invitation.go)
- [union.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go)
- [appearance.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/appearance.go)
- [publicapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go)
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go)
- [http.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go)
- [provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go)
- [userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/userapi.go)
- [limiter.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ratelimit/limiter.go)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [Web API：/api/v1/**](#web-apiajavav1)
6. [Admin API：/api/admin/**](#admin-apiaajimin)
7. [Public API：/api/public/v1/**、根路径兼容接口](#public-apiapipublicv1根路径兼容接口)
8. [OIDC 端点](#oidc-端点)
9. [Yggdrasil API：/api/yggdrasil/**](#yggdrasil-apiapiyggdrasil)
10. [依赖关系分析](#依赖关系分析)
11. [性能与限流](#性能与限流)
12. [错误码与响应约定](#错误码与响应约定)
13. [安全与防护](#安全与防护)
14. [版本策略与向后兼容承诺](#版本策略与向后兼容承诺)
15. [调试建议](#调试建议)
16. [结论](#结论)

## 简介
SkinNexus 是一个 Minecraft 皮肤站后端，提供玩家个人空间、材质库、联盟 Union、主题市场、OIDC 身份认证、以及 Yggdrasil 兼容接口。其对外 API 按用途划分为五族：

| API 族 | URL 前缀 | 典型使用者 | 鉴权方式 |
|---|---|---|---|
| Web API | `/api/v1/**` | 浏览器 SPA、插件前端 | Session Cookie（`skin_session`）；部分只读端点匿名 |
| Admin API | `/api/admin/v1/**` | 站点管理员、运维脚本 | Web Session + 权限 或 `X-Admin-Token` |
| Public API | `/api/public/v1/**`、`/{player}.json`、`/usm/**`、`/skin/**`、`/cape/**` | 官网、第三方网站、旧客户端 | 匿名；CORS 开放 |
| OIDC 端点 | `/.well-known/openid-configuration`、`/authorize`、`/oauth/token`、`/device_authorization`、`/userinfo` 等 | 启动器、OAuth/OIDC 集成方 | OIDC Token、Device Code、授权码、Session |
| Yggdrasil API | `/api/yggdrasil/**` | Minecraft 启动器、Authlib-Injector | Access Token、用户名+密码、Server ID |

所有 JSON 响应统一为包含 `error`、`message`、`code` 的错误信封；成功响应以业务字段为主。Yggdrasil 和 Public API 保留历史形状，不随内部实现随意变更。

**章节来源**
- [main.go:1-35](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L1-L35)

## 项目结构
服务器入口在 `server/cmd/skin-nexus/main.go`，它加载配置、打开数据库、执行迁移、挂载各模块的 HTTP Handler：

```mermaid
graph TB
    Main["服务入口<br/>server/cmd/skin-nexus/main.go"] --> WebAPI["Web API<br/>internal/webapi"]
    Main --> AdminAPI["Admin API<br/>internal/adminapi"]
    Main --> PublicAPI["Public API<br/>internal/publicapi"]
    Main --> OIDC["OIDC Provider<br/>internal/oidc"]
    Main --> Ygg["Yggdrasil API<br/>internal/ygg"]
    Main --> Security["安全头中间件<br/>security_headers.go"]
    Main --> Store["数据库存储层<br/>internal/store"]
    Main --> RateLimit["限流器<br/>internal/ratelimit"]
```

**图表来源**
- [main.go:1-35](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L1-L35)
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)
- [adminapi.go:40-190](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L40-L190)
- [publicapi.go:30-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L30-L80)
- [provider.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L120-L200)
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)

**章节来源**
- [main.go:1-35](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L1-L35)

## 核心组件
- **Web API Backend**：负责注册、登录、Profile、材质上传、角色管理、衣橱、材质库、Union 用户面、安装向导、通知、邮箱验证等。
- **Admin API Backend**：提供用户管理、玩家管理、设置面板、邀请码、Union 运维、外观/SEO/主题市场、审计日志、访问日志、作业队列、OIDC Client 管理等。
- **Public API Backend**：提供公开只读 Player 查询、CustomSkinAPI R1、USM、Legacy PNG。
- **OIDC Provider**：基于 zitadel OIDC 引擎，提供 Discovery、Authorize、Token、Device、Userinfo、Revoke、Introspect、Keys 等。
- **Yggdrasil Service**：实现 authenticate、refresh、validate、invalidate、signout、join、hasJoined、profile、批量 profile 查找。
- **Rate Limiter**：内存滑动窗口 + 失败锁定，用于防猜解、防滥用。
- **Security Headers**：全局 CSP、X-Frame-Options、Referrer-Policy、Permissions-Policy、Sandbox。

**章节来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L1-L60)
- [publicapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L1-L40)
- [provider.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L1-L60)
- [service.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L1-L60)
- [limiter.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ratelimit/limiter.go#L1-L40)
- [security_headers.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/security_headers.go#L1-L40)

## 架构总览
```mermaid
sequenceDiagram
    participant Browser as "浏览器/SPA"
    participant WebAPI as "/api/v1"
    participant AdminAPI as "/api/admin/v1"
    participant PublicAPI as "/api/public/v1"
    participant OIDC as "OIDC Provider"
    participant Ygg as "/api/yggdrasil"
    participant DB as "数据库"

    Browser->>WebAPI: POST /api/v1/login
    WebAPI->>DB: 校验密码、创建会话
    WebAPI-->>Browser: {ok, session cookie}

    Browser->>WebAPI: GET /api/v1/me
    WebAPI->>DB: 读取当前用户
    WebAPI-->>Browser: {uid, nickname, ...}

    AdminAPI->>AdminAPI: X-Admin-Token 或 Session 鉴权
    AdminAPI->>DB: 管理操作
    AdminAPI-->>AdminAPI: 写入审计日志

    PublicAPI->>DB: 公开只读查询
    PublicAPI-->>Browser: 公开数据

    OIDC->>OIDC: authorize/token/device/userinfo
    OIDC->>DB: 持久化客户端、令牌、刷新令牌
    OIDC-->>Client: access_token/id_token/refresh_token

    Ygg->>Ygg: authenticate/refresh/validate/join/profile
    Ygg->>DB: 查用户、令牌、角色
    Ygg-->>Launcher: Yggdrasil 协议响应
```

**图表来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)
- [adminapi.go:40-190](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L40-L190)
- [publicapi.go:30-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L30-L80)
- [provider.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L120-L200)
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)

## Web API：/api/v1/**

### 鉴权模型
- 大多数端点要求 Session Cookie `skin_session`。
- 仅 `GET /api/v1/skinlib`、`GET /api/v1/stats`、`GET /api/v1/announcement`、`GET /api/v1/site-config`、`GET /api/v1/setup/status` 允许匿名。
- Union 子路由始终注册，但模块关闭时返回 404。

```mermaid
flowchart TD
    Start["收到 /api/v1/* 请求"] --> CheckPath{"是否匿名端点？"}
    CheckPath -->|是| AllowAnon["允许匿名处理"]
    CheckPath -->|否| ReadCookie["读取 skin_session Cookie"]
    ReadCookie --> HasSession{"存在有效会话？"}
    HasSession -->|否| Return401["返回 401 未登录"]
    HasSession -->|是| ResolveUID["解析 uid"]
    ResolveUID --> Continue["进入业务处理器"]
```

**图表来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)
- [webapi.go:460-500](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L460-L500)

### 通用请求/响应约定
- Content-Type：`application/json`。
- 错误体：`{"error":"code","message":"人类可读消息","code":"code"}`。
- 分页参数：`page`、`pageSize`；列表响应通常带 `total`。
- 请求体上限：非上传路由 1 MiB。

#### 常用 curl 示例
```bash
curl -s -c cookies.txt -X POST https://example.com/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username":"...","password":"..."}'

curl -s -b cookies.txt https://example.com/api/v1/me
```

#### 常用 JavaScript 示例
```javascript
await fetch("/api/v1/me", { credentials: "include" });
```

**章节来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)
- [webapi.go:460-500](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L460-L500)

### 注册与登录
| 方法 | URL | 鉴权 | 请求体 | 响应 | 错误 |
|---|---|---|---|---|---|
| POST | `/api/v1/register` | 匿名 | 用户名、密码、邀请码、邮箱等（由 `site-config` 决定） | `{ok:true}` | 重复标识、邀请码无效、格式错误 |
| POST | `/api/v1/login` | 匿名 | `username`、`password` | `{ok:true}`，设置 `skin_session` | 凭据错误、账号被锁 |
| POST | `/api/v1/logout` | Session | 无 | `{ok:true}` | 401 |

**章节来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)

### Profile 与账户
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/me` | Session | 无 | 用户基本信息 | 当前会话用户 |
| PUT | `/api/v1/me/profile` | Session | `nickname?`、`email?` | `{ok:true}` | 昵称 2–24 字符，邮箱唯一；改邮箱会重置已验证状态 |
| DELETE | `/api/v1/me` | Session | `password` | `{ok:true}` | 需密码二次确认；禁止管理员自删；级联删除会话、令牌、衣橱等 |
| PUT | `/api/v1/me/avatar` | Session | `textureId` | `{ok:true}` | 只能使用自己拥有的 skin 类型材质 |
| DELETE | `/api/v1/me/avatar` | Session | 无 | `{ok:true}` | 恢复默认头像 |

**章节来源**
- [profile.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/profile.go#L1-L120)

### 角色管理
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/me/players` | Session | 无 | 角色列表 | 含 UUID、名称、材质槽 |
| POST | `/api/v1/me/players` | Session | 角色名 | `{pid,...}` | 受每用户上限限制 |
| PUT | `/api/v1/me/players/{id}/name` | Session | `name` | `{ok:true}` | 本地可配置规则校验 |
| DELETE | `/api/v1/me/players/{id}` | Session | 无 | `{ok:true}` | 所有者校验 |
| PUT | `/api/v1/me/players/{id}/skin` | Session | `textureId` | `{ok:true}` | 必须是该角色的 skin |
| PUT | `/api/v1/me/players/{id}/cape` | Session | `textureId` | `{ok:true}` | 必须是该角色的 cape |

**章节来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)

### 材质上传与管理
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/me/textures` | Session | 无 | 材质列表 | 含 hash、model、type、url |
| POST | `/api/v1/me/textures` | Session | multipart/form-data | `{tid,...}` | 独立文件上限，超过 1 MiB 仍走自有上限 |
| DELETE | `/api/v1/me/textures/{tid}` | Session | 无 | `{ok:true}` | 所有者校验 |

**章节来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)

### 密码与找回
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| POST | `/api/v1/me/password` | Session | `currentPassword`、`newPassword` | `{ok:true}` | 新密码至少 8 字符；成功后吊销 Yggdrasil token、OIDC grant、其他会话 |
| POST | `/api/v1/password/forgot` | 匿名 | `email` | `{ok:true}` | 邮件未配置时返回 503；未知邮箱也返回相同 200，防止枚举 |
| POST | `/api/v1/password/reset` | 匿名 | `token`、`password` | `{ok:true}` | 单用、30 分钟 TTL、digest 存储 |

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant API as "Web API"
    participant Mail as "SMTP"
    participant Store as "Store"

    Client->>API: POST /api/v1/password/forgot
    API->>Store: 查邮箱是否存在
    Store-->>API: 存在或不存在
    API->>Mail: 发送重置链接（失败也不暴露差异）
    Mail-->>API: 发送结果
    API-->>Client: {ok:true}

    Client->>API: POST /api/v1/password/reset
    API->>Store: 校验并消耗 reset token
    Store-->>API: 成功
    API->>Store: 吊销令牌、grant、其他会话
    API-->>Client: {ok:true}
```

**图表来源**
- [password.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/password.go#L1-L120)
- [password.go:120-277](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/password.go#L120-L277)

**章节来源**
- [password.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/password.go#L1-L120)
- [password.go:120-277](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/password.go#L120-L277)

### 邮箱验证
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| POST | `/api/v1/email/verify` | Session | 无 | `{ok:true}` | 向当前会话用户的邮箱发送验证链接 |
| POST | `/api/v1/email/confirm` | 匿名 | `token` | `{ok:true}` | 一次性验证 token |

**章节来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)

### 通知
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/me/notifications` | Session | 无 | 通知列表 | 拉取式收件箱 |
| POST | `/api/v1/me/notifications/read` | Session | 无 | `{ok:true}` | 标记已读 |

**章节来源**
- [webapi.go:220-420](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L220-L420)

### 衣橱 Closet
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/me/closet` | Session | `q?`、`type?`、`page?` | `{closet:[], total}` | 搜索、过滤、分页 |
| GET | `/api/v1/me/wearable` | Session | `type=skin\|cape`、`q?`、`page?` | `{textures:[], total}` | 可穿戴材质集合 |
| POST | `/api/v1/me/closet` | Session | `textureId`、`itemName?` | `{ok:true, created}` | 收藏材质，幂等 |
| PUT | `/api/v1/me/closet/{id}` | Session | `itemName` | `{ok:true}` | 重命名别名 |
| DELETE | `/api/v1/me/closet/{id}` | Session | 无 | `{ok:true}` | 移除收藏 |

```mermaid
flowchart TD
    Start["POST /api/v1/me/closet"] --> Parse["解析 textureId"]
    Parse --> Valid{"textureId 有效？"}
    Valid -->|否| BadReq["400 textureId required"]
    Valid -->|是| Add["添加到衣橱"]
    Add --> Found{"材质存在？"}
    Found -->|否| NotFound["404 texture not found"]
    Found -->|是| OK["200 ok:true"]
```

**图表来源**
- [closet.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/closet.go#L1-L120)

**章节来源**
- [closet.go:1-181](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/closet.go#L1-L181)

### 材质库 Skinlib
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/skinlib` | 匿名 | `filter?`、`keyword?`、`uploader?`、`sort?`、`page?` | `{items:[], total, page, perPage}` | 匿名仅见公开材质；管理员可见更多 |
| POST | `/api/v1/skinlib/{tid}/like` | Session | 无 | `{ok:true, created, likes}` | 收藏 = 加入衣橱 |
| DELETE | `/api/v1/skinlib/{tid}/like` | Session | 无 | `{ok:true, likes}` | 取消收藏 |
| PATCH | `/api/v1/skinlib/{tid}` | Session | `name?`、`detail?`、`source?`、`sourceUrl?`、`public?`、`model?` | `{ok:true}` | 所有者改名/隐私/来源控制 |
| POST | `/api/v1/skinlib/{tid}/report` | Session | 举报内容 | `{ok:true}` | 提交举报 |

**章节来源**
- [skinlib.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/skinlib.go#L1-L200)

### Union 用户面
Union 相关路由始终注册，但启用开关关闭时整体返回 404，使“禁用”与“路由不存在”不可区分。

| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/union/servers` | Session | 无 | `{servers:[], version}` | 联盟服务器列表，60 秒缓存 |
| GET | `/api/v1/union/detail` | Session | `uuid` | hub 原始详情 | 目标 uuid 必须属于当前用户 |
| GET | `/api/v1/union/unmapped` | Session | `name` | `{profiles:[]}` | 名称冲突候选 |
| POST | `/api/v1/union/bind` | Session | `uuid` | `{token}` | 获取绑定 token，hub 侧 2 分钟 TTL |
| POST | `/api/v1/union/bindto` | Session | `uuid`、`token` | `{ok:true}` | 通过 token 绑定 |
| POST | `/api/v1/union/unbind` | Session | 无 | `{ok:true}` | 解绑 |
| POST | `/api/v1/union/remapuuid` | Session | `uuid`、`newUuid` | `{ok:true}` | UUID 映射调整 |

```mermaid
sequenceDiagram
    participant UI as "Union 页面"
    participant WebAPI as "Web API"
    participant Hub as "Union Hub"

    UI->>WebAPI: GET /api/v1/union/servers
    WebAPI->>Hub: 拉取服务器列表
    Hub-->>WebAPI: 服务器文档
    WebAPI-->>UI: {servers, version}

    UI->>WebAPI: POST /api/v1/union/bind {uuid}
    WebAPI->>WebAPI: 校验 uuid 归属
    WebAPI->>Hub: Bind(uuid)
    Hub-->>WebAPI: {token}
    WebAPI-->>UI: {token}
```

**图表来源**
- [union_user.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/union_user.go#L1-L120)
- [union_user.go:120-312](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/union_user.go#L120-L312)

**章节来源**
- [union_user.go:1-312](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/union_user.go#L1-L312)

### 安装向导 Setup
安装向导是单向门：完成之后任何调用返回 404。若设置了 `SKIN_SETUP_TOKEN`，则首次初始化需要匹配该 token。

| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/setup/status` | 匿名 | 无 | `{needs_setup, token_required}` | 不返回 token 本身 |
| POST | `/api/v1/setup` | 匿名（但可能受 setup_token 保护） | `site_name`、`site_url`、`nickname`、`email`、`password`、`player_limit`、`skin_domains`、`setup_token?` | `{ok:true, uid, site_url, env_base_url, mismatch}` | 创建超级管理员、写入站点选项 |

**章节来源**
- [setup.go:1-169](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/setup.go#L1-L169)

## Admin API：/api/admin/**

### 鉴权模型
Admin API 支持两种等价身份：
1. Web Session：登录后具有 legacy admin 权限的用户。
2. 机器令牌：请求头 `X-Admin-Token`，对应环境变量 `SKIN_ADMIN_TOKEN`。

当使用机器令牌时，上下文中的 actor UID 为 0，代表“运维机器身份”。部分敏感操作（如权限端点）对机器身份直接拒绝。

```mermaid
flowchart TD
    Req["/api/admin/v1/*"] --> Auth{"Session 有 admin 权限？"}
    Auth -->|是| AdminOK["放行"]
    Auth -->|否| Token{"X-Admin-Token 匹配 SKIN_ADMIN_TOKEN？"}
    Token -->|是| Machine["机器身份，actorUID=0"]
    Token -->|否| Deny["401/403"]
```

**图表来源**
- [adminapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L1-L40)

**章节来源**
- [adminapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L1-L60)

### 用户管理 usermgmt
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/users` | Admin | 分页、搜索 | `{users:[], total}` | 用户列表 |
| POST | `/api/admin/v1/users/{id}/password` | Admin | `password` | `{ok:true}` | 强制重置密码；长度 ≥ 8；同步吊销 Yggdrasil token 与 OIDC grant |
| PUT | `/api/admin/v1/users/{id}/email` | Admin | `email` | `{ok:true}` | 受 inlineGuard 约束 |
| PUT | `/api/admin/v1/users/{id}/nickname` | Admin | `nickname` | `{ok:true}` | 受 inlineGuard 约束 |
| PUT | `/api/admin/v1/users/{id}/verification` | Admin | `verified` | `{ok:true}` | 受 inlineGuard 约束 |
| PUT | `/api/admin/v1/users/{id}/permission` | Admin | `permission` | `{ok:true}` | 机器身份禁止修改权限 |
| DELETE | `/api/admin/v1/users/{id}` | Admin | 无 | `{ok:true}` | SUPER_ADMIN 不可删；uid 1 保护；inlineGuard 禁止自删 |

inlineGuard 规则：
- 不能编辑自己。
- 目标权限必须严格低于操作者。
- 机器身份跳过身份守卫，但权限端点除外。

**章节来源**
- [usermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/usermgmt.go#L1-L200)

### 玩家管理 playermgmt
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/players` | Admin | `q?`、`uid?`、`page?` | `{players:[], total, page}` | 角色列表 |
| PUT | `/api/admin/v1/players/{pid}/name` | Admin | `name` | `{ok:true, uuid}` | 名称规则校验；UUID 零漂移保护 |
| PUT | `/api/admin/v1/players/{pid}/owner` | Admin | `uid` | `{ok:true}` | 转移所有者；旧 owner 的 Yggdrasil token 失效 |
| PUT | `/api/admin/v1/players/{pid}/textures` | Admin | `type=skin\|cape`、`textureId?` | `{ok:true}` | 槽位类型必须匹配材质类型 |
| DELETE | `/api/admin/v1/players/{pid}` | Admin | 无 | `{ok:true}` | 审计 + Union 生命周期广播 |

**章节来源**
- [playermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/playermgmt.go#L1-L200)

### 设置 settings
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/settings` | Admin | 无 | `{settings:[{key,value,default,desc,group,secret,set}]}` | 白名单键；secret 不回显 value |
| PUT | `/api/admin/v1/settings` | Admin | `key`、`value`、`clear?` | `{ok:true}` | 白名单校验；布尔、数字、CSV、正则等按 key 分别校验 |

重要行为：
- `smtp_pass`、`union_member_key`、`union_oauth2_sig_private_key` 等 secret 字段：空值表示“保持原值”，必须显式 clear 才清除。
- 热切换键包括 `union_enabled`、`require_verification`、`ygg_mojang_fallback`、`cdn_enabled` 等。
- 重启键包括 `site_name`、`site_url`、`skin_domains`、`union_enable_update`、`union_enable_oauth2`、`union_queryemail_mode`、`union_oauth2_sig_private_key`、`union_oauth2_sig_public_key` 等。

**章节来源**
- [settings.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/settings.go#L1-L200)

### 邀请码 invitation
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/invitation-codes` | Admin | 无 | `{free:[], used:[]}` | 免费/已用邀请码 |
| POST | `/api/admin/v1/invitation-codes` | Admin | `amount`、`description` | `{codes:[...]}` | amount 钳制到 1–1000 |
| PUT | `/api/admin/v1/invitation-codes` | Admin | `id`、`description` | `{ok:true}` | 编辑描述 |

**章节来源**
- [invitation.go:1-79](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/invitation.go#L1-L79)

### Union 运维 union
Union 管理路由仅在依赖注入后注册；模块关闭时整段返回 404。

| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/union/status` | Admin | 无 | `{...}` | 签名密钥指纹、版本等 |
| POST | `/api/admin/v1/union/rotation/resume` | Admin | 无 | `{ok:true}` | 恢复每日轮换暂停 |
| POST | `/api/admin/v1/union/ops/key-update` | Admin | 无 | `{switched, key_fingerprint, private_key_version}` | 手动触发一次 hub 密钥轮换 |
| POST | `/api/admin/v1/union/ops/serverlist` | Admin | 无 | `{serverlist:...}` | 拉取成员站点列表 |
| POST | `/api/admin/v1/union/ops/roster-sync` | Admin | 无 | `{profiles:count}` | 全量推送本地角色列表 |
| POST | `/api/admin/v1/union/ops/diagnose` | Admin | 无 | `{status,data,key_fingerprint,...}` | 连通性诊断 |
| GET | `/api/admin/v1/union/blacklist` | Admin | 透传 query | 透传 hub 响应 | 黑名单查询代理 |
| POST | `/api/admin/v1/union/blacklist` | Admin | `email`、`reason` | 透传 hub 响应 | 添加黑名单 |
| PUT | `/api/admin/v1/union/blacklist/{id}/invalidate` | Admin | 无 | 透传 hub 响应 | 释放封禁（记录保留） |
| DELETE | `/api/admin/v1/union/blacklist/{id}` | Admin | 无 | 透传 hub 响应 | 永久删除记录 |

**章节来源**
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go#L1-L200)

### 外观 appearance、SEO、主题
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/seo` | Admin | 无 | SEO 设置对象 | 站点标题、描述、关键词等 |
| POST | `/api/admin/v1/seo/oneclick` | Admin | 无 | 预填默认值 | 预览保存效果 |
| POST | `/api/admin/v1/seo` | Admin | SEO 设置对象 | `{ok:true}` | 保存 SEO |
| GET | `/api/admin/v1/appearance` | Admin | 无 | 外观设置对象 | CSS/JS/主题 |
| POST | `/api/admin/v1/appearance` | Admin | 外观设置对象 | `{ok:true}` | 保存外观 |
| GET | `/api/admin/v1/themes` | Admin | 无 | `{themes:[]}` | 已安装主题 |
| GET | `/api/admin/v1/themes/market` | Admin | 无 | 主题市场目录 | 可选功能 |
| POST | `/api/admin/v1/themes/market/install` | Admin | 主题 id | `{ok:true}` | 从市场安装 |
| DELETE | `/api/admin/v1/themes/market/{id}` | Admin | 无 | `{ok:true}` | 卸载主题 |
| POST | `/api/admin/v1/themes/upload` | Admin | 主题包 | `{ok:true}` | 上传本地主题包 |

**章节来源**
- [appearance.go:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/appearance.go#L1-L101)

### 审计与访问日志
| 方法 | URL | 鉴权 | 响应 | 说明 |
|---|---|---|---|---|
| GET | `/api/admin/v1/audit` | Admin | 审计条目列表 | 管理操作审计 |
| GET | `/api/admin/v1/access-logs` | Admin | 访问日志列表 | Web、Ygg、Union 入站流量观测 |

**章节来源**
- [adminapi.go:40-190](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L40-L190)

## Public API：/api/public/v1/**、根路径兼容接口

### 公开只读 API
| 方法 | URL | 鉴权 | 路径参数 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/public/v1/players/byname/{name}` | 匿名 | `name` | `{id,name,skins:{default\|slim},cape}` | 按名称查询 |
| GET | `/api/public/v1/players/byuuid/{uuid}` | 匿名 | `uuid` | 同上 | 按 UUID 查询 |

CORS：`Access-Control-Allow-Origin:*`，支持 `GET`、`OPTIONS`。

**章节来源**
- [publicapi.go:30-160](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L30-L160)

### CustomSkinAPI R1
| 方法 | URL | 鉴权 | 响应 | 说明 |
|---|---|---|---|---|
| GET | `/{player}.json` | 匿名 | `{username, skins:{default\|slim:hash}, cape:hash}` | 根路径兼容接口，优先于 SPA 路由 |
| HEAD | `/{player}.json` | 匿名 | 空体 | 探测 |

注意：此接口返回的是材质 hash，不是完整 URL；完整 URL 应使用 `/api/public/v1/players/byname/{name}`。

**章节来源**
- [publicapi.go:30-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L30-L120)

### USM 与 Legacy PNG
| 方法 | URL | 鉴权 | 响应 | 说明 |
|---|---|---|---|---|
| GET | `/usm/{player}.json` | 匿名 | USM 风格 JSON | 旧版 USM 兼容 |
| GET | `/skin/{player}.png` | 匿名 | `image/png` | 旧版皮肤图片 |
| GET | `/cape/{player}.png` | 匿名 | `image/png` | 旧版披风图片 |

**章节来源**
- [publicapi.go:30-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L30-L80)

## OIDC 端点

### 发现与密钥
| 方法 | URL | 鉴权 | 响应 | 说明 |
|---|---|---|---|---|
| GET | `/.well-known/openid-configuration` | 匿名 | OIDC 发现文档 | 包含 issuer、scopes、claims、shared_client_id、RS256 |
| GET | `/keys` | 匿名 | JWK Set | OIDC 公钥 |

支持的 scope：
- `openid`、`profile`、`email`、`offline_access`
- `Yggdrasil.PlayerProfiles.Read`
- `Yggdrasil.PlayerProfiles.Select`
- `Yggdrasil.Server.Join`

支持的 claim：
- `sub`、`iss`、`aud`、`exp`、`iat`、`auth_time`、`sid`
- `email`、`email_verified`、`nickname`、`picture`
- `selectedProfile`、`availableProfiles`

**章节来源**
- [provider.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L60-L200)

### 授权流程
| 方法 | URL | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/authorize` | 匿名用户跳转登录页 | Authorization Code Flow |
| GET | `/authorize/callback` | 匿名回调 | 授权码回调 |
| POST | `/oauth/token` | 匿名 | 换取 access_token、id_token、refresh_token |
| POST | `/device_authorization` | 匿名 | Device Code Flow |
| POST | `/revoke` | 匿名 | 撤销 token |
| POST | `/end_session` | 匿名 | 登出 |

```mermaid
sequenceDiagram
    participant Launcher as "启动器"
    participant OP as "OIDC Provider"
    participant SPA as "登录页"
    participant Store as "OIDC 存储"

    Launcher->>OP: POST /device_authorization
    OP-->>Launcher: {device_code,user_code,verification_uri,...}
    Launcher->>OP: 轮询 /oauth/token
    OP->>SPA: 引导用户设备验证
    SPA->>OP: /authorize/callback
    OP->>Store: 持久化授权
    OP-->>Launcher: access_token,id_token,refresh_token
```

**图表来源**
- [provider.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L120-L200)

**章节来源**
- [provider.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L120-L200)

### Userinfo
| 方法 | URL | 鉴权 | 响应 | 说明 |
|---|---|---|---|---|
| GET | `/userinfo` | Bearer Token | 用户信息 | 标准 OIDC userinfo |
| GET | `/yggc/userinfo` | Bearer Token | 用户信息 | Yggdrasil 兼容 userinfo 路径 |

**章节来源**
- [provider.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L120-L200)

### 授权应用管理
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| GET | `/api/v1/oidc/tokens` | Session | 无 | `{tokens:[{jti,client_id,scopes,selected_pid,created_at,expires_at}]}` | 当前用户的活跃 OIDC access token |
| POST | `/api/v1/oidc/tokens/revoke` | Session | `jti?`、`all?` | `{ok:true,scope}` | 撤销单个 jti 或全部授权 |

**章节来源**
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/userapi.go#L1-L110)

## Yggdrasil API：/api/yggdrasil/**

### 元数据
| 方法 | URL | 鉴权 | 响应 | 说明 |
|---|---|---|---|---|
| GET | `/api/yggdrasil/` | 匿名 | `{meta,skinDomains,signaturePublickey}` | ALI 兼容元数据 |

响应包含：
- `meta.serverName`
- `meta.implementationName` = `"SkinNexus"`
- `meta.implementationVersion`
- `meta.links.homepage`、`register`
- `meta.feature.non_email_login` = true
- `meta.feature.openid_configuration_url`（可选）
- `skinDomains`：动态计算域名白名单
- `signaturePublickey`：Yggdrasil 签名公钥

额外头：
- `X-Authlib-Injector-API-Location`
- `Access-Control-Allow-Origin:*`
- `Access-Control-Allow-Methods:"GET, HEAD"`

**章节来源**
- [http.go:60-160](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L160)

### 认证端点
| 方法 | URL | 鉴权 | 请求体 | 响应 | 错误语义 |
|---|---|---|---|---|---|
| POST | `/api/yggdrasil/authserver/authenticate` | 匿名 | `username`、`password`、`agent?` | `{accessToken,clientToken,username,uuid,...}` | 鉴权失败（含凭据错误、邮箱未验证）统一 403 `Invalid credentials. Invalid username or password.` |
| POST | `/api/yggdrasil/authserver/refresh` | 匿名 | `accessToken` | `{accessToken,...}` | 无效 token → 403 |
| POST | `/api/yggdrasil/authserver/validate` | 匿名 | `accessToken`、`clientToken` | 204 无体 | 令牌不匹配/无效 → 403 `Invalid token.` |
| POST | `/api/yggdrasil/authserver/invalidate` | 匿名 | `accessToken` | 204 无体 | 恒 204，无效 token 也返回 204 |
| POST | `/api/yggdrasil/authserver/signout` | 匿名 | `username`、`password` | 204 无体 | 恒 204（冻结契约），受 same-username gap 限流 |

### 服务端点
| 方法 | URL | 鉴权 | 请求体 | 响应 | 说明 |
|---|---|---|---|---|---|
| POST | `/api/yggdrasil/sessionserver/session/minecraft/join` | 匿名 | `accessToken`、`serverId` | 204 或错误 | 客户端加入服务器 |
| GET | `/api/yggdrasil/sessionserver/session/minecraft/hasJoined?accessToken=...&serverId=...` | 匿名 | query | 200 或 204 | 服务器验证 join |
| GET | `/api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}` | 匿名 | path | signed profile | 按 UUID 获取角色 |
| POST | `/api/yggdrasil/api/profiles/minecraft` | 匿名 | `["名字", …]`（昵称数组，不是 UUID） | 批量 profile | 最多 `ygg_search_profile_max` |
| GET | `/api/yggdrasil/api/users/profiles/minecraft/{name}` | 匿名 | path | profile by name | 名称查找 |

```mermaid
sequenceDiagram
    participant Launcher as "启动器"
    participant Ygg as "Yggdrasil API"
    participant Store as "Store"
    participant Fallback as "Mojang 兜底"

    Launcher->>Ygg: POST /authenticate
    Ygg->>Store: 验证用户名+密码
    Store-->>Ygg: 用户信息
    Ygg-->>Launcher: accessToken + clientToken

    Launcher->>Ygg: POST /sessionserver/session/minecraft/join
    Ygg->>Store: 保存 join session
    Store-->>Ygg: 成功
    Ygg-->>Launcher: 204 No Content
```

**图表来源**
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L120)
- [service.go:60-160](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L60-L160)

**章节来源**
- [http.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L200)
- [service.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L60-L200)

## 依赖关系分析

```mermaid
graph LR
    WebAPI["webapi.Backend"] --> Store["store.Mysql"]
    WebAPI --> Texture["texture.Store"]
    WebAPI --> YggSvc["ygg.Service"]
    WebAPI --> Union["union.Outbound"]
    WebAPI --> Account["account.Service"]

    AdminAPI["adminapi.Backend"] --> Store
    AdminAPI --> YggSvc
    AdminAPI --> Account
    AdminAPI --> Jobs["jobs.Store"]

    PublicAPI["publicapi.Backend"] --> Store
    PublicAPI --> Texture

    OIDC["oidc.Provider"] --> OIDCStore["oidc.Storage"]
    OIDC --> Engine["zitadel op.Provider"]

    YggAPI["ygg.API"] --> YggSvc
    YggAPI --> Fallback["ygg.Fallback"]
```

**图表来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L1-L60)
- [publicapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L1-L40)
- [provider.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L1-L60)
- [http.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L1-L60)

**章节来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L1-L60)
- [publicapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L1-L40)
- [provider.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L1-L60)
- [http.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L1-L60)

## 性能与限流

### 请求体限制
- Web API 非上传路由：1 MiB。
- Admin API 非包上传路由：1 MiB。
- 材质上传：绕过 1 MiB 限制，但处理器自身施加文件上限，默认最大 2 MiB，可通过设置面板调整。

### 速率限制
`ratelimit.Limiter` 提供两层保护：
1. **滑动窗口**：按 key 统计时间窗口内请求数。
2. **失败锁定**：连续失败达到阈值后锁定一段时间。

Key 空间：
- IP 窗口：`ip:<address>`
- 标识失败：`id:<identifier>`
- 密码找回：`pwf-ip:<address>`、`pwf-mail:<lowercase email>`

Yggdrasil 还额外支持：
- `ygg_rate_limit`：同名认证最小间隔毫秒。
- `ygg_tokens_limit`：每用户令牌上限。
- `ygg_search_profile_max`：批量 profile 查找上限。

```mermaid
flowchart TD
    Start["请求进入"] --> WindowCheck["滑动窗口检查"]
    WindowCheck --> Allowed{"允许？"}
    Allowed -->|否| TooMany["429 too many requests"]
    Allowed -->|是| CredentialCheck["凭据校验"]
    CredentialCheck --> Success{"成功？"}
    Success -->|否| Fail["记录失败"]
    Success -->|是| Succeed["清除失败计数"]
    Fail --> Locked{"达到锁定阈值？"}
    Locked -->|是| Lockout["锁定 failWin"]
    Locked -->|否| Next["继续"]
```

**图表来源**
- [limiter.go:1-187](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ratelimit/limiter.go#L1-L187)

**章节来源**
- [webapi.go:420-500](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L420-L500)
- [adminapi.go:160-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L160-L200)
- [limiter.go:1-187](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ratelimit/limiter.go#L1-L187)
- [service.go:160-240](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/service.go#L160-L240)

## 错误码与响应约定

### Web/Admin API 错误信封
所有非成功响应都遵循：
```json
{
  "error": "具体错误码",
  "message": "面向用户的英文或本地化消息",
  "code": "具体错误码"
}
```

常见错误码包括：
- `MsgUnauthorized`：未登录。
- `MsgBadBody`：JSON 解析失败。
- `MsgInternal`：内部错误。
- `MsgConflict`：重复资源。
- `MsgForbidden`：权限不足。
- `MsgTooLong`：输入过长。
- `MsgInvalidValue`：非法值。
- `MsgMissingField`：缺少必填字段。
- `MsgRateLimited`：触发限流。

### Yggdrasil 错误形状
Yggdrasil 使用历史形状：
```json
{
  "error": "错误代码",
  "errorMessage": "错误消息"
}
```
其中 204 No Content 表示“未找到/已完成”，不应转换为 4xx。

**章节来源**
- [webapi.go:460-500](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L460-L500)
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L120-L200)

## 安全与防护

### CSRF 与 XSS
- 全站启用 CSP：`default-src 'self'`，script/style 允许 `'unsafe-inline'` 以支持自定义 CSS/JS、主题包、插件包。
- `X-Frame-Options`：主页面 DENY，插件 iframe 允许 SAMEORIGIN。
- `Referrer-Policy`：same-origin。
- `Permissions-Policy`：禁用地理位置、麦克风、摄像头、支付、USB、interest cohort。
- HTML 文档 sandbox：插件 UI 以 `allow-scripts allow-forms` 隔离。

### 鉴权
- Web API：Session Cookie。
- Admin API：Session + 权限 或 `X-Admin-Token`。
- OIDC：Bearer Token、Authorization Code、Device Code。
- Yggdrasil：Access Token、用户名+密码。
- Public API：匿名。

### 输入校验
- 昵称：2–24 字符，字母、数字、下划线、中文。
- 邮箱：基础正则校验。
- 密码：最少 8 字符，Argon2id 哈希。
- 角色名：官方/CJK/UTF-8/自定义正则。
- CDN Header 白名单：禁止 `authorization`、`cookie`、`host`、`content-length`、`content-type`。

**章节来源**
- [security_headers.go:1-73](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/security_headers.go#L1-L73)
- [webapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/webapi.go#L1-L60)
- [settings.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/settings.go#L1-L200)

## 版本策略与向后兼容承诺

| 层面 | 策略 | 说明 |
|---|---|---|
| 内部 API 路径 | `/api/v1/**`、`/api/admin/v1/**`、`/api/public/v1/**` | 版本号出现在路径中，便于未来演进 |
| Yggdrasil API | 完全兼容历史形状 | 错误体、204 语义、metadata 形状冻结 |
| Public API | 只读兼容 | CustomSkinAPI R1、USM、Legacy PNG 维持现有 caller |
| OIDC | 标准 OIDC 1.0 | 依赖 zitadel oidc v3 |
| 向后兼容 | 历史路径优先 | 根路径 `/{player}.json` 先于 SPA catch-all |
| 设置项 | 白名单机制 | 未知 key 直接拒绝，避免任意写 |
| Union 模块 | 热开关 | 关闭时整段 404，与路由缺失一致 |

构建版本信息：
- `version`：默认 `0.5.0`。
- `commit`、`buildTime`、`buildBranch`：由 ldflags 或 VCS stamp 注入。

**章节来源**
- [main.go:30-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L30-L60)
- [http.go:60-160](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/ygg/http.go#L60-L160)
- [publicapi.go:30-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/publicapi/publicapi.go#L30-L120)
- [provider.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/oidc/provider.go#L60-L200)

## 调试建议

### 浏览器开发者工具
- Network 面板：查看请求 URL、Header、Body、响应状态码。
- Application 面板：查看 `skin_session` Cookie。
- Console：观察前端错误映射，例如 `error`、`code`。

### curl 抓包
```bash
# 登录并保存 Cookie
curl -s -c cookies.txt -X POST https://example.com/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test"}'

# 携带 Cookie 访问受保护接口
curl -s -b cookies.txt https://example.com/api/v1/me

# 测试 Admin API
curl -s -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
  https://example.com/api/admin/v1/overview

# 测试 OIDC Discovery
curl -s https://example.com/.well-known/openid-configuration

# 测试 Yggdrasil Metadata
curl -s https://example.com/api/yggdrasil/
```

### 日志关联
- 审计日志：`/api/admin/v1/audit`，记录用户管理、玩家管理、设置变更、Union 操作、Setup 完成等。
- 访问日志：`/api/admin/v1/access-logs`，记录 Web、Ygg、Union 入站流量。
- 系统日志：服务端打印密码重置邮件失败、Union 上游失败、插件钩子 panic、Token digest 重写等信息。

**章节来源**
- [adminapi.go:40-190](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/adminapi.go#L40-L190)
- [password.go:120-277](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webapi/password.go#L120-L277)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/adminapi/union.go#L1-L200)

## 结论
SkinNexus 的 API 体系围绕五个清晰边界组织：Web API 服务于 SPA 用户面，Admin API 提供运维与管理能力，Public API 保障第三方只读集成，OIDC 提供现代身份协议，Yggdrasil 保证 Minecraft 生态兼容。系统在鉴权、限流、输入校验、CSP、审计等方面提供了较完整的生产可用能力。集成方应优先使用 `/api/public/v1/**` 与 OIDC/Yggdrasil 稳定契约，避免依赖内部实现细节，并在异常分支中尊重 204、403、429 等历史语义。
