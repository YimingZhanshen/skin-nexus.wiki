# API 参考

**本文引用的文件**
- [main.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go)
- [webapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/webapi.go)
- [profile.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/profile.go)
- [closet.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/closet.go)
- [skinlib.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/skinlib.go)
- [union_user.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/union_user.go)
- [setup.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/setup.go)
- [password.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/password.go)
- [adminapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/adminapi.go)
- [usermgmt.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/usermgmt.go)
- [playermgmt.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/playermgmt.go)
- [settings.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/settings.go)
- [invitation.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/invitation.go)
- [union.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/union.go)
- [appearance.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/appearance.go)
- [publicapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/publicapi/publicapi.go)
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go)
- [http.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go)
- [provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/oidc/provider.go)
- [userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/oidc/userapi.go)
- [limiter.go](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ratelimit/limiter.go)
- [README.md](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/README.md)

## 目录
1. [引言](#引言)
2. [项目结构与路由总览](#项目结构与路由总览)
3. [鉴权与通用约定](#鉴权与通用约定)
4. [Web API：玩家端 /api/v1/**](#web-api玩家端apiv1)
5. [管理 API：/api/admin/**](#管理-apia-admin)
6. [公开 API：/api/public/v1/**、CustomSkinAPI、USM、Legacy PNG](#公开-apia-publicv1customskinapiusmlegacy-png)
7. [OIDC 端点](#oidc-端点)
8. [Yggdrasil 兼容接口：/api/yggdrasil/**](#yggdrasil-兼容接口apiggydrasil)
9. [依赖与版本策略](#依赖与版本策略)
10. [性能、限流与安全](#性能限流与安全)
11. [故障排查指南](#故障排查指南)
12. [结语](#结语)

## 引言
SkinNexus 是一个自托管的 Minecraft 皮肤站，提供玩家端 Web API、管理员面板 API、公开只读 API、OIDC 身份提供方以及 Yggdrasil 兼容接口。它面向三类调用方：
- 浏览器中的玩家前端（Session Cookie）。
- 启动器与第三方系统（OIDC access token、Yggdrasil token）。
- 服务器后台集成（X-Admin-Token 或管理员 Session）。

本参考文档按 API 族分组，给出每个端点的 HTTP 方法、URL、请求体、响应体、错误码、鉴权方式、示例和注意事项。

**章节来源**
- [README.md:1-109](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/README.md#L1-L109)

## 项目结构与路由总览
服务入口在 `server/cmd/skin-nexus/main.go`，注册以下根级路由：
- `/api/yggdrasil/**`：Yggdrasil 兼容接口。
- `/api/v1/**`：玩家端 Web API。
- `/api/admin/**`：管理员 API。
- `/api/public/v1/**`：公开只读 API。
- `/textures/{hash}`：纹理文件。
- `/skin/{player}.png`、`/cape/{player}.png`、`/usm/{player}.json`：旧版兼容。
- `/*`：SPA 静态资源与页面。
- OIDC 路径由 OIDC Provider 包装：`/.well-known/openid-configuration`、`/authorize`、`/oauth/token`、`/device_authorization`、`/userinfo`、`/keys`、`/revoke`、`/end_session`、`/api/v1/oidc/**`、`/device.html`。

```mermaid
graph TB
    Entry["服务入口<br/>server/cmd/skin-nexus/main.go"]
    WebAPI["玩家端 Web API<br/>server/internal/webapi"]
    AdminAPI["管理员 API<br/>server/internal/adminapi"]
    PublicAPI["公开只读 API<br/>server/internal/publicapi"]
    OIDC["OIDC 提供方<br/>server/internal/oidc"]
    Ygg["Yggdrasil 实现<br/>server/internal/ygg"]

    Entry --> WebAPI
    Entry --> AdminAPI
    Entry --> PublicAPI
    Entry --> OIDC
    Entry --> Ygg
```

**图表来源**
- [main.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L1-L40)
- [adminapi.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/adminapi.go#L1-L80)
- [webapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/webapi.go#L1-L40)
- [publicapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/publicapi/publicapi.go#L1-L40)
- [provider.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/oidc/provider.go#L1-L40)
- [http.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L1-L40)

**章节来源**
- [main.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L1-L40)

## 鉴权与通用约定

### 鉴权方式
| 范围 | 鉴权方式 | 说明 |
|---|---|---|
| 玩家端 Web API `/api/v1/**` | Session Cookie | Cookie 名为 `skin_session`；未登录返回 401。 |
| 管理员 API `/api/admin/**` | Session Cookie 或 X-Admin-Token | 具备管理员权限的会话，或 `SKIN_ADMIN_TOKEN` 环境变量对应的机器令牌。 |
| 公开 API `/api/public/v1/**` | 匿名 | 只读，无鉴权。 |
| CustomSkinAPI、USM、Legacy PNG | 匿名 | 只读兼容接口。 |
| OIDC 端点 | OIDC token / Session | `/authorize`、`/device` 走授权流程；`/userinfo`、`/token`、`/revoke` 等由 OIDC 引擎处理；“已授权应用”列表用 Session。 |
| Yggdrasil `/api/yggdrasil/**` | Yggdrasil Token | 使用 authserver 下发的 opaque token；部分只读端点可接受无 token 的特定行为。 |

### 通用错误格式
- 玩家端与管理端统一返回 JSON：`{ "error": "...", "message": "...", "code": "..." }`。
- Yggdrasil 使用历史形状：`{ "error": "...", "errorMessage": "..." }`。
- 204 No Content 是 Yggdrasil 语义的一部分，不能替换为 4xx/5xx。

### CSRF 与 XSS
- 玩家端基于站点 Session Cookie，遵循 SameSite=Lax；跨站 POST 会被浏览器阻止。
- 公开 API 对官网集成开放 CORS，但仅限 GET/OPTIONS。
- 管理员设置保存时，CSS/JS 与 SEO 内容会经过引擎校验与消毒。

### 通用限制
- 管理员 JSON 接口请求体上限为 1 MiB。
- 注册、登录、密码找回、Yggdrasil 认证等受速率限制与失败锁定保护。

**章节来源**
- [webapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/webapi.go#L1-L40)
- [adminapi.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/adminapi.go#L1-L80)
- [provider.go:80-160](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/oidc/provider.go#L80-L160)
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L120-L200)
- [limiter.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ratelimit/limiter.go#L1-L60)

## Web API：玩家端 /api/v1/**

所有玩家端端点默认要求已登录 Session。未登录统一返回 401，错误消息使用英文 code + 本地化 message。

### 用户资料与账号
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| PUT | `/api/v1/me/profile` | Session | `{ nickname?, email? }` | `{ ok: true }` | 400 无效昵称/邮箱/空字段；409 昵称或邮箱重复；403 插件守卫拒绝 |
| DELETE | `/api/v1/me` | Session | `{ password }` | `{ ok: true }` | 401 未登录/密码错误；403 管理员不可自删 |
| PUT | `/api/v1/me/avatar` | Session | `{ textureId }` | `{ ok: true }` | 400 无效 ID；403 不是你的材质；422 只能用 skin |
| DELETE | `/api/v1/me/avatar` | Session | 无 | `{ ok: true }` | 401 未登录 |

- 修改邮箱会把邮箱验证状态重置为未验证。
- 注销账号会删除会话、令牌、衣柜条目、角色映射；纹理与审计行保留。

**curl 示例**
```bash
curl -X PUT https://skin.example.com/api/v1/me/profile \
  -H "Content-Type: application/json" \
  --cookie "skin_session=..." \
  -d '{"nickname":"NewNick"}'
```

**JavaScript 示例**
```javascript
await fetch("/api/v1/me/profile", {
  method: "PUT",
  credentials: "include",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ nickname: "NewNick" })
});
```

**章节来源**
- [profile.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/profile.go#L1-L120)

### 衣柜 closet
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/v1/me/closet` | Session | 查询参数：`q`、`type`、`page`、`pageSize`（默认 50，上限 200） | `{ closet: [...], total: number }` | 401 |
| GET | `/api/v1/me/wearable?type=skin\|cape` | Session | `type` 必须为 skin 或 cape | `{ textures: [...] }` | 400 类型非法；401 |
| POST | `/api/v1/me/closet` | Session | `{ textureId, itemName? }` | `{ ok: true, created: boolean }` | 400 缺少 textureId；404 材质不存在 |
| PUT | `/api/v1/me/closet/{id}` | Session | `{ itemName }` | `{ ok: true }` | 400 无效 id；404 衣柜条目不存在 |
| DELETE | `/api/v1/me/closet/{id}` | Session | 无 | `{ ok: true }` | 400 无效 id；404 衣柜条目不存在 |

- 收藏操作幂等：重复添加不会创建重复项。
- wearable 列表是“可穿戴”材质的精简视图，用于 UI 选择器。

**curl 示例**
```bash
curl "https://skin.example.com/api/v1/me/closet?type=skin&page=1" \
  --cookie "skin_session=..."
```

**章节来源**
- [closet.go:1-169](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/closet.go#L1-L169)

### 皮肤库 skinlib
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/v1/skinlib` | 可选 Session | `filter`、`keyword`、`uploader`、`sort`、`page` | `{ items: [...], total, page, perPage: 20 }` | 内部错误 |
| POST | `/api/v1/skinlib/{tid}/like` | Session | 无 | `{ ok: true, created, likes }` | 400 无效 tid；404 材质不存在 |
| DELETE | `/api/v1/skinlib/{tid}/like` | Session | 无 | `{ ok: true, likes }` | 404 未收藏 |
| PATCH | `/api/v1/skinlib/{tid}` | Session | `{ name?, detail?, source?, sourceUrl?, public?, model? }` | `{ ok: true }` | 400 字段超长/来源非法；403 非拥有者 |

- 匿名用户只能看到公开材质；管理员可见更多。
- like/unlike 实际写入衣柜条目，保持与旧站语义一致。
- PATCH 支持改名、改描述、标记原创/二创/转载及隐私开关。

**curl 示例**
```bash
curl -X POST https://skin.example.com/api/v1/skinlib/123/like \
  --cookie "skin_session=..."
```

**章节来源**
- [skinlib.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/skinlib.go#L1-L200)

### Union 联盟成员端点
这些端点仅在启用 Union 模块时存在；关闭时返回 404。

| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/v1/union/servers` | Session | 无 | `{ servers: [...], version }` | 404 模块禁用；502 上游不可用 |
| GET | `/api/v1/union/detail?uuid=` | Session | 无 | 上游 profile 原始结构 | 400 非法 uuid；403 非拥有者；502 |
| GET | `/api/v1/union/unmapped?name=` | Session | 无 | `{ profiles: [...] }` | 400 缺少 name；502 |
| POST | `/api/v1/union/bind` | Session | `{ uuid }` | `{ token }` | 400 请求体非法；403 非拥有者；502 |
| POST | `/api/v1/union/bindto` | Session | `{ uuid, token }` | 绑定结果 | 400 缺少 token；403 非拥有者；502 |
| POST | `/api/v1/union/unbind` | Session | `{ uuid }` | 解绑结果 | 403 非拥有者；502 |
| POST | `/api/v1/union/remapuuid` | Session | `{ me, target }` | 重映射结果 | 403 非拥有者；502 |

- UUID 支持带连字符或不带连字符形式，服务端归一化。
- 所有变更都校验目标 player 属于当前登录用户。

**curl 示例**
```bash
curl -X POST https://skin.example.com/api/v1/union/bind \
  --cookie "skin_session=..." \
  -H "Content-Type: application/json" \
  -d '{"uuid":"a1b2c3d4e5f6..."}'
```

**章节来源**
- [union_user.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/union_user.go#L1-L200)

### 初始化向导 setup
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/v1/setup/status` | 匿名 | 无 | `{ needs_setup: boolean }` | 内部错误 |
| POST | `/api/v1/setup` | 匿名 | `{ site_name, site_url, nickname, email, password, player_limit, skin_domains[] }` | `{ ok: true, uid, site_url, env_base_url, mismatch }` | 404 已完成；400 输入非法；409 昵称或邮箱已存在 |

- 该接口仅在新站未初始化时可用，完成后永久 404。
- `site_url` 必须是绝对 http(s) URL；未填 email 默认 `admin@localhost`。
- 成功后写入 `setup_done` 并记录审计日志。

**curl 示例**
```bash
curl -X POST https://skin.example.com/api/v1/setup \
  -H "Content-Type: application/json" \
  -d '{
    "site_name":"My Server",
    "site_url":"https://skin.example.com",
    "nickname":"Admin",
    "email":"admin@example.com",
    "password":"securepass123"
  }'
```

**章节来源**
- [setup.go:1-123](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/setup.go#L1-L123)

### 密码与找回密码
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| POST | `/api/v1/me/password` | Session | `{ currentPassword, newPassword }` | `{ ok: true }` | 400 新密码过短/与旧密码相同；401 旧密码错误 |
| POST | `/api/v1/password/forgot` | 匿名 | `{ email }` | `{ ok: true }` | 400 邮箱非法；429 频率过高；503 未配置 SMTP |
| POST | `/api/v1/password/reset` | 匿名 | `{ token, password }` | `{ ok: true }` | 400 令牌无效/过期/已使用；401 未找到账户 |

- 修改密码会吊销所有 Yggdrasil token、OIDC/启动器授权、其他 Web 会话。
- 找回密码不泄露邮箱是否存在：未知邮箱也返回 `{ ok: true }`。
- 重置令牌为 32 字节随机数，数据库只存 SHA-256，TTL 30 分钟，一次性消耗。

**curl 示例**
```bash
curl -X POST https://skin.example.com/api/v1/password/forgot \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com"}'
```

**章节来源**
- [password.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/password.go#L1-L200)

## 管理 API：/api/admin/**

管理员 API 需要以下任一条件：
- 已登录且账号具有管理员权限。
- 请求头携带 `X-Admin-Token`，值等于 `SKIN_ADMIN_TOKEN` 环境变量。

所有管理员 JSON 接口请求体上限为 1 MiB。

### 概览、状态、诊断、审计
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/overview` | 管理员 | 无 | 站点概览 | 401/403 |
| GET | `/api/admin/v1/status` | 管理员 | 无 | 运行时快照 | 401/403 |
| GET | `/api/admin/v1/diagnostics` | 管理员 | 无 | 部署自检六项 | 401/403 |
| POST | `/api/admin/v1/mail-test` | 管理员（仅 Web 会话，`X-Admin-Token` 被拒） | 无 | `{ok: true, to: "a***@example.com", host: "smtp.example.com"}` | 403/503/400/502 |
| GET | `/api/admin/v1/textures` | 管理员 | `page`（每页 50） | `{textures: [{id, uid, name, type, model, hash, public, moderation, uploadAt}], total, page}` | 401/403 |
| GET | `/api/admin/v1/audit` | 管理员 | `page`（每页 100） | `{audit: [{id, actorUid, action, detail, createdAt}], total, page}` | 401/403 |

**curl 示例**
```bash
curl -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
  https://skin.example.com/api/admin/v1/status
```

**章节来源**
- [adminapi.go:40-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/adminapi.go#L40-L120)

### 用户管理 usermgmt
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/users` | 管理员 | 分页参数 | `{ users: [...] }` | 401/403 |
| POST | `/api/admin/v1/users/{id}/password` | 管理员 | `{ password }` | `{ ok: true }` | 400 非法 id/密码过短；404 用户不存在；403 权限不足 |
| PUT | `/api/admin/v1/users/{id}/email` | 管理员 | `{ email }` | `{ ok: true }` | 409 邮箱重复；403 权限守卫拒绝 |
| PUT | `/api/admin/v1/users/{id}/nickname` | 管理员 | `{ nickname }` | `{ ok: true }` | 409 昵称重复；403 |
| PUT | `/api/admin/v1/users/{id}/verification` | 管理员 | `{ verified: boolean }` | `{ ok: true }` | 403 |
| PUT | `/api/admin/v1/users/{id}/permission` | 管理员 | `{ permission: number }` | `{ ok: true }` | 403；machine fallback 禁止直接调此端点 |
| DELETE | `/api/admin/v1/users/{id}` | 管理员 | 无 | `{ ok: true }` | 400 超管/引导账号不可删；403 权限守卫 |

- 内联编辑受 blessing 风格守卫：不允许编辑自己，只能操作权限严格更低的目标。
- 强制改密会吊销目标用户的 Yggdrasil token 与 OIDC 授权。
- SUPER_ADMIN（permission ≥ 2）不可被删除。

**curl 示例**
```bash
curl -X PUT https://skin.example.com/api/admin/v1/users/42/email \
  -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"new@example.com"}'
```

**章节来源**
- [usermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/usermgmt.go#L1-L200)

### 玩家管理 playermgmt
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/players` | 管理员 | `q`、`uid`、`page` | `{ players: [...], total, page }` | 401/403 |
| PUT | `/api/admin/v1/players/{pid}/name` | 管理员 | `{ name }` | `{ ok: true, uuid }` | 400 名称规则非法；409 名称重复；500 UUID 漂移守卫失败 |
| PUT | `/api/admin/v1/players/{pid}/owner` | 管理员 | `{ uid }` | `{ ok: true }` | 404 新用户不存在；500 |
| PUT | `/api/admin/v1/players/{pid}/textures` | 管理员 | `{ type:"skin"\|"cape", textureId?:number }` | `{ ok: true }` | 400 类型非法/类型与槽位不匹配；404 材质不存在 |
| DELETE | `/api/admin/v1/players/{pid}` | 管理员 | 无 | `{ ok: true }` | 404 玩家不存在 |

- 改名后服务端执行 UUID 零漂移检查。
- 转移所有者会吊销原拥有者的 Yggdrasil token。

**curl 示例**
```bash
curl -X PUT https://skin.example.com/api/admin/v1/players/100/name \
  -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Steve"}'
```

**章节来源**
- [playermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/playermgmt.go#L1-L200)

### 设置 settings
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/settings` | 管理员 | 无 | `{ settings: [{ key, value, default, restart, desc, group, secret, set }] }` | 401/403 |
| PUT | `/api/admin/v1/settings` | 管理员 | `{ key, value, clear? }` | `{ ok: true, key, value, setting: {...} }` | 400 未知 key/布尔值非法/数值越界/CDN 头名非法/secret 留空 |

- 白名单机制：只有声明的 key 可写。
- 某些 key 立即生效，某些需要重启。
- 敏感字段（如 SMTP 密码、Union 密钥）GET 不返回值，PUT 留空表示保持不变。

**curl 示例**
```bash
curl -X PUT https://skin.example.com/api/admin/v1/settings \
  -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key":"require_verification","value":"true"}'
```

**章节来源**
- [settings.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/settings.go#L1-L200)

### 邀请码 invitation
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/invitation-codes` | 管理员 | 无 | `{ free: [...], used: [...] }` | 500 |
| POST | `/api/admin/v1/invitation-codes` | 管理员 | `{ amount, description }` | `{ codes: [...] }` | 400 非法请求体 |
| PUT | `/api/admin/v1/invitation-codes` | 管理员 | `{ id, description }` | `{ ok: true }` | 400 缺少字段；404 邀请码不存在 |

- `amount` 自动钳制到 1–1000。

**curl 示例**
```bash
curl -X POST https://skin.example.com/api/admin/v1/invitation-codes \
  -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount":10,"description":"Test batch"}'
```

**章节来源**
- [invitation.go:1-79](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/invitation.go#L1-L79)

### Union 管理 union
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/union/status` | 管理员 | 无 | 签名者状态、指纹、版本 | 404 模块禁用 |
| POST | `/api/admin/v1/union/rotation/resume` | 管理员 | 无 | `{ ok: true }` | 409 冲突 |
| POST | `/api/admin/v1/union/ops/key-update` | 管理员 | 无 | `{ switched, key_fingerprint, private_key_version }` | 502 |
| POST | `/api/admin/v1/union/ops/serverlist` | 管理员 | 无 | `{ serverlist }` | 502 |
| POST | `/api/admin/v1/union/ops/roster-sync` | 管理员 | 无 | `{ profiles: number }` | 502 |
| POST | `/api/admin/v1/union/ops/diagnose` | 管理员 | 无 | `{ status, data, ... }` | 502 |
| GET | `/api/admin/v1/union/blacklist?q=&page=` | 管理员 | 透传到上游 | 上游代理状态+body | 502 |
| POST | `/api/admin/v1/union/blacklist` | 管理员 | `{ email, reason }` | 上游代理状态+body | 400 缺 email；502 |
| PUT | `/api/admin/v1/union/blacklist/{id}/invalidate` | 管理员 | 无 | 上游代理状态+body | 400 缺 id；502 |
| DELETE | `/api/admin/v1/union/blacklist/{id}` | 管理员 | 无 | 上游代理状态+body | 502 |

- 模块禁用时整棵子树返回 404。
- blacklist 查询/增删改以代理方式透传上游 Union 的状态码与响应体。

**curl 示例**
```bash
curl -X POST https://skin.example.com/api/admin/v1/union/ops/key-update \
  -H "X-Admin-Token: YOUR_ADMIN_TOKEN"
```

**章节来源**
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/union.go#L1-L200)

### 外观 appearance、SEO、主题
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| GET | `/api/admin/v1/appearance` | 管理员 | 无 | 外观设置 | 401/403 |
| POST | `/api/admin/v1/appearance` | 管理员 | 外观 Settings | `{ ok: true }` | 400 校验失败；401/403 |
| GET | `/api/admin/v1/seo` | 管理员 | 无 | SEO 设置 | 401/403 |
| POST | `/api/admin/v1/seo` | 管理员 | SEO Settings | `{ ok: true }` | 400；401/403 |
| POST | `/api/admin/v1/seo/oneclick` | 管理员 | 无 | 填充后的预览 | 401/403 |
| GET | `/api/admin/v1/themes` | 管理员 | 无 | `{ themes: [...] }` | 401/403 |
| GET | `/api/admin/v1/themes/market` | 管理员 | 无 | 主题市场目录 | 401/403 |
| POST | `/api/admin/v1/themes/market/install` | 管理员 | 安装请求 | 安装结果 | 401/403 |
| DELETE | `/api/admin/v1/themes/market/{id}` | 管理员 | 无 | 卸载结果 | 401/403 |
| POST | `/api/admin/v1/themes/upload` | 管理员 | 主题包上传 | 上传结果 | 401/403 |

**curl 示例**
```bash
curl -X GET https://skin.example.com/api/admin/v1/seo \
  -H "X-Admin-Token: YOUR_ADMIN_TOKEN"
```

**章节来源**
- [appearance.go:1-95](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/appearance.go#L1-L95)

## 公开 API：/api/public/v1/**、CustomSkinAPI、USM、Legacy PNG

公开 API 面向服务器官网、插件和第三方读取皮肤数据。全部只读，无需鉴权，并对官网集成开启 CORS。

### SkinNexus 公开 API
| 方法 | URL | 鉴权 | 成功响应 | 主要错误 |
|---|---|---|---|---|
| GET | `/api/public/v1/players/byname/{name}` | 匿名 | `{ id, name, skins:{default\|slim}, cape? }` | 404 |
| GET | `/api/public/v1/players/byuuid/{uuid}` | 匿名 | 同上 | 404 |

响应中 `skins.default` 对应标准模型，`skins.slim` 对应 slim 模型；`cape` 是披风 URL。

**curl 示例**
```bash
curl "https://skin.example.com/api/public/v1/players/byname/Steve"
```

### CustomSkinAPI R1
| 方法 | URL | 鉴权 | 成功响应 | 主要错误 |
|---|---|---|---|---|
| GET/HEAD | `/{player}.json`（根路径） | 匿名 | `{ username, skins:{default\|slim}, cape:hash }` | 404 |

这是旧有外部集成常用形状，返回的是 hash 而非完整 URL。

**curl 示例**
```bash
curl "https://skin.example.com/Steve.json"
```

### USM 兼容
| 方法 | URL | 鉴权 | 成功响应 | 主要错误 |
|---|---|---|---|---|
| GET | `/usm/{player}.json` | 匿名 | USM 风格 profile | 404 |

### Legacy PNG
| 方法 | URL | 鉴权 | 成功响应 | 主要错误 |
|---|---|---|---|---|
| GET | `/skin/{player}.png` | 匿名 | 原始 PNG | 404 |
| GET | `/cape/{player}.png` | 匿名 | 原始 PNG | 404 |

**章节来源**
- [publicapi.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/publicapi/publicapi.go#L1-L200)

## OIDC 端点

SkinNexus 使用 zitadel/oidc 作为 OpenID Connect 提供方，支持的 scope 包括：
- `openid`、`profile`、`email`、`offline_access`
- `Yggdrasil.PlayerProfiles.Read`
- `Yggdrasil.PlayerProfiles.Select`
- `Yggdrasil.Server.Join`

### Discovery 与公共元数据
| 方法 | URL | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/.well-known/openid-configuration` | 匿名 | 发现文档，包含 shared_client_id、scopes、claims、device authorization 等 |
| GET | `/keys` | 匿名 | JWK 公钥集合 |

**curl 示例**
```bash
curl https://skin.example.com/.well-known/openid-configuration
```

### 授权与令牌
| 方法 | URL | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/authorize` | 用户 Session | 授权请求，跳转到设备确认页或 SPA |
| POST | `/oauth/token` | client_secret_post 或 none | 换取 access token、refresh token |
| POST | `/device_authorization` | 匿名 | 获取 device code + user_code |
| GET | `/api/v1/oidc/tokens` | Session | 查看当前用户的访问令牌清单 |
| POST | `/api/v1/oidc/tokens/revoke` | Session | 撤销单个 jti 或全部授权 |

- `/device` 和设备确认流程通过 `/device.html` 暴露最小可用表单。
- “已授权应用”列表位于 `/api/v1/oidc/tokens`，撤销支持 `{ jti }` 或 `{ all: true }`。

**curl 示例：获取设备码**
```bash
curl -X POST https://skin.example.com/device_authorization \
  -H "Content-Type: application/json" \
  -d '{"client_id":"YOUR_CLIENT_ID"}'
```

**curl 示例：刷新令牌**
```bash
curl -X POST https://skin.example.com/oauth/token \
  -H "Content-Type: application/json" \
  -d '{"grant_type":"refresh_token","refresh_token":"...","client_id":"..."}'
```

**curl 示例：查看已授权应用**
```bash
curl https://skin.example.com/api/v1/oidc/tokens \
  --cookie "skin_session=..."
```

**章节来源**
- [provider.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/oidc/provider.go#L1-L200)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/oidc/userapi.go#L1-L110)

## Yggdrasil 兼容接口：/api/yggdrasil/**

Yggdrasil 接口用于启动器免密登录和服务器加入校验，完全兼容 legacy 行为。

### 元数据
| 方法 | URL | 鉴权 | 成功响应 |
|---|---|---|---|
| GET | `/api/yggdrasil` | 匿名 | `{ meta, skinDomains, signaturePublickey }` |

响应包含 `meta.serverName`、`implementationName`、`implementationVersion`、`links`、`feature.non_email_login`，以及皮肤域名白名单与 PEM 签名公钥。同时返回 `X-Authlib-Injector-API-Location` 和 CORS 头。

**curl 示例**
```bash
curl https://skin.example.com/api/yggdrasil
```

### 认证与会话
| 方法 | URL | 鉴权 | 请求体 | 成功响应 | 主要错误 |
|---|---|---|---|---|---|
| POST | `/api/yggdrasil/authserver/authenticate` | Yggdrasil 凭据 | `{ username, password, clientToken?, requestUser? }` | 下发不透明 access token、clientToken、availableProfiles | 403 凭据错误；429 限流 |
| POST | `/api/yggdrasil/authserver/refresh` | Yggdrasil token | `{ accessToken, clientToken?, requestUser?, selectedProfile? }` | 刷新 token | 403 无效 token |
| POST | `/api/yggdrasil/authserver/validate` | Yggdrasil token | `{ accessToken, clientToken? }` | 成功 204 | 403 Invalid token |
| POST | `/api/yggdrasil/authserver/invalidate` | Yggdrasil token | `{ accessToken }` | 204 | 204 找不到 session |
| POST | `/api/yggdrasil/authserver/signout` | Yggdrasil 凭据 | `{ username, password }` | 204（恒） | 204 |
| POST | `/api/yggdrasil/sessionserver/session/minecraft/join` | Yggdrasil token | `{ accessToken, selectedProfile, serverId }` | 204 成功 | 403 权限错误；204 未找到 |
| GET | `/api/yggdrasil/sessionserver/session/minecraft/hasJoined` | 服务器 | `?serverId&username&ip` | 200 或 204 | 204 未加入 |
| GET | `/api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}` | 匿名 | 无 | 签名 profile | 204 未找到 |
| POST | `/api/yggdrasil/api/profiles/minecraft` | 匿名 | 名称数组（JSON 字符串数组） | 批量 profile | 超限 403 `ForbiddenOperationException` |
| GET | `/api/yggdrasil/api/users/profiles/minecraft/{name}` | 匿名 | 无 | 按名称查找 | 204 |

- validate/hasJoined 的“未找到”返回 204，而不是 404，因为客户端把 4xx/5xx 视为网络错误。
- 批量 profile 查询默认上限为 5，可通过设置调整，最大 100。
- Mojang 兜底可通过设置热开关控制：本地未命中时回源官方 sessionserver。

**curl 示例：批量查角色**
```bash
curl -X POST https://skin.example.com/api/yggdrasil/api/profiles/minecraft \
  -H "Content-Type: application/json" \
  -d '["a1b2c3d4...","e5f6g7h8..."]'
```

**curl 示例：服务器加入校验**
```bash
curl "https://skin.example.com/api/yggdrasil/sessionserver/session/minecraft/hasJoined?serverId=SERVER_ID&username=Steve&uuid=UUID"
```

**章节来源**
- [http.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L1-L200)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L1-L120)

## 依赖与版本策略

### 版本标识
服务内置版本号来自构建信息，默认值为 `0.5.0`，可通过 ldflags 覆盖。

### 向后兼容承诺
仓库明确列出不可破坏的契约：
1. `/api/yggdrasil/**` 的原语义：204 行为、错误体形状、毫秒时间戳、PEM 签名格式。
2. 玩家 UUID 零漂移：改名不重新计算 UUID。
3. 持久化数据与 blessing-skin-server 存储约定同构，可直迁。
4. `internal/union` 的 wire 契约与 `internal/plugin` 的 hook 合约冻结。

此外：
- Yggdrasil 的错误体和 204 语义是“冻结”的。
- 公开 API 的 CustomSkinAPI、USM、legacy PNG 是现有调用方使用的兼容面。
- 管理员设置采用白名单，新增 key 不会破坏已有行为。
- Union 模块关闭时，相关路由整体消失，避免暴露不稳定实现。

**章节来源**
- [main.go:40-80](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/cmd/skin-nexus/main.go#L40-L80)
- [README.md:80-109](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/README.md#L80-L109)
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L120-L200)
- [publicapi.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/publicapi/publicapi.go#L1-L40)

## 性能、限流与安全

### 限流机制
内置内存限速器提供两层保护：
- 滑动窗口：按 IP 限制单位时间内的请求数。
- 失败锁定：按 identifier 统计连续失败次数，达到阈值后锁定一段时间。

适用场景：
- 注册、登录、Yggdrasil authenticate/refresh。
- 密码找回按 IP 和邮箱双键限流。
- Yggdrasil 同名认证间隔可通过设置调整。

```mermaid
flowchart TD
    Start["进入认证端点"] --> CheckWindow["检查 IP 滑动窗口"]
    CheckWindow --> WindowOK{"允许?"}
    WindowOK -->|否| RateLimit["返回 429 频率过高"]
    WindowOK -->|是| CheckFail["检查失败锁定"]
    CheckFail --> Locked{"已锁定?"}
    Locked -->|是| RetryAfter["返回 429 含重试时间"]
    Locked -->|否| HandleAuth["执行业务认证"]
    HandleAuth --> Success{"认证成功?"}
    Success -->|是| ClearFail["清除失败计数"]
    Success -->|否| RecordFail["记录失败并可能锁定"]
    ClearFail --> End["结束"]
    RecordFail --> End
    RateLimit --> End
    RetryAfter --> End
```

**图表来源**
- [limiter.go:1-187](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ratelimit/limiter.go#L1-L187)

### 封禁与门禁
- 认证端点支持每 IP 请求上限和同账号连续失败锁定。
- Yggdrasil 支持同名认证最小间隔、每用户 token 数量上限、批量 profile 查询上限。
- 邮箱验证门控可通过设置开启，并可设置宽限期。
- Union 黑名单通过管理端代理上游黑名单接口。

### XSS 与注入防护
- 管理员设置保存时对 CSS/JS 进行校验，异常返回 400。
- CDN 真实 IP 头白名单禁止将 `Authorization`、`Cookie`、`Host`、`Content-Length`、`Content-Type` 作为 IP 来源。
- 文本字段普遍做 trim 和长度限制。

**章节来源**
- [limiter.go:1-187](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ratelimit/limiter.go#L1-L187)
- [settings.go:120-220](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/settings.go#L120-L220)
- [service.go:100-180](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/service.go#L100-L180)

## 故障排查指南

### 浏览器开发者工具
- 打开 Network 面板，查看 `/api/v1/me`、`/api/admin/v1/status`、`/api/yggdrasil` 的请求头与响应体。
- 确认 `skin_session` Cookie 是否随请求发送。
- 如果是跨域官网集成，检查 `/api/public/v1/**` 是否返回 `Access-Control-Allow-Origin: *`。

### curl 抓包建议
- 玩家端：
  ```bash
  curl -v -X GET https://skin.example.com/api/v1/me/closet --cookie "skin_session=..."
  ```
- 管理员端：
  ```bash
  curl -v -H "X-Admin-Token: YOUR_ADMIN_TOKEN" \
    https://skin.example.com/api/admin/v1/status
  ```
- Yggdrasil：
  ```bash
  curl -v -X POST https://skin.example.com/api/yggdrasil/authserver/authenticate \
    -H "Content-Type: application/json" \
    -d '{"username":"Player","password":"Secret"}'
  ```
- OIDC discovery：
  ```bash
  curl -v https://skin.example.com/.well-known/openid-configuration
  ```

### 日志关联
- 管理员面板提供访问日志、通信日志和操作审计，可用于关联一次失败的登录或权限变更。
- 密码找回、Union 上游失败、OIDC 撤销等操作会记录审计行。
- Yggdrasil 流量可选择接入访问日志侧车，不影响协议响应。

**章节来源**
- [adminapi.go:40-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/adminapi.go#L40-L120)
- [password.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/webapi/password.go#L120-L200)
- [union.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/adminapi/union.go#L120-L200)
- [http.go:40-120](https://github.com/YimingZhanshen/skin-nexus/blob/e268fd0/server/internal/ygg/http.go#L40-L120)

## 结语
SkinNexus 的 API 体系分为五层：玩家端 Web API、管理员 API、公开只读 API、OIDC 端点和 Yggdrasil 兼容接口。设计重点在于：
- 玩家端和管理端使用统一的 JSON 错误契约。
- Yggdrasil 保留历史语义，确保启动器和服务器无缝切换。
- OIDC 提供完整的设备码授权、refresh 轮换和授权撤销能力。
- 管理员 API 提供白名单式设置、Union 管理、外观 SEO 和审计观测。
- 限流、失败锁定、CSRF、XSS 防护贯穿认证、注册、密码找回和管理设置。

在实际集成前，请先确认部署的反向代理是否正确传递 `X-Forwarded-Proto` 与 `X-Forwarded-For`，并备份签名密钥。若你是自动化调用方，建议优先使用管理员 token 或 OIDC token，而不是复制浏览器 Cookie。
