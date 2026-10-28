# API 参考

**本文引用的文件**
- [README.md](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/README.md)
- [webapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go)
- [profile.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/profile.go)
- [closet.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/closet.go)
- [skinlib.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/skinlib.go)
- [union_user.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/union_user.go)
- [setup.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/setup.go)
- [password.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/password.go)
- [adminapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go)
- [usermgmt.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/usermgmt.go)
- [playermgmt.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/playermgmt.go)
- [settings.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go)
- [invitation.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/invitation.go)
- [union.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/union.go)
- [appearance.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/appearance.go)
- [publicapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/publicapi/publicapi.go)
- [provider.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go)
- [userapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/userapi.go)
- [service.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/service.go)
- [http.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go)
- [limiter.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ratelimit/limiter.go)

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [Web API：玩家端 /api/v1/**](#web-api玩家端apiv1)
6. [管理 API：/api/admin/**](#管理-apiaadmin)
7. [公开 API：/api/public/v1/**、CustomSkinAPI、USM、旧版 PNG](#公开-apia-publicv1customskinapiusm旧版-png)
8. [OIDC 端点](#oidc-端点)
9. [Yggdrasil：/api/yggdrasil/**](#yggdrasilapiggydrasil)
10. [鉴权方式与权限模型](#鉴权方式与权限模型)
11. [限流、封禁与安全防护](#限流封禁与安全防护)
12. [版本策略与向后兼容承诺](#版本策略与向后兼容承诺)
13. [性能特性](#性能特性)
14. [调试指南](#调试指南)
15. [故障排查](#故障排查)
16. [结论](#结论)

## 简介

SkinNexus（肤枢）是一个自托管的 Minecraft 皮肤站，提供玩家皮肤上传与管理、角色管理、皮肤库、联盟成员站绑定、管理员面板、OIDC 免密登录、Yggdrasil 外置登录兼容以及 CustomSkinAPI / USM / legacy PNG 公开只读接口。其文档和源码将 Web API、管理 API、公开 API、OIDC 端点和 Yggdrasil 端点分别组织在独立包中，并通过 `main` 组装到同一个 HTTP 服务上。

当前仓库 README 显示版本为 v0.1.0，并明确把 `/api/yggdrasil/**`、玩家 UUID 零漂移、持久化数据与 blessing-skin-server 存储约定、Union wire 契约和 Plugin hook 契约列为“不可破坏”的兼容契约。

**章节来源**
- [README.md:1-146](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/README.md#L1-L146)

## 项目结构

从 API 视角看，服务端按“功能族 + 访问面”划分：

| 路径前缀 | 包 | 职责 |
|---|---|---|
| `/api/v1/**` | `webapi` | 玩家端注册、登录、资料、纹理、衣柜、皮肤库、站点设置入口、Union 用户侧 |
| `/api/admin/v1/**` | `adminapi` | 站长侧用户、玩家、邀请码、设置、Union、外观与主题、审计、访问日志 |
| `/api/public/v1/**`、`/{player}.json`、`/usm/`、`/skin/`、`/cape/` | `publicapi` | 公开只读玩家信息、CustomSkinAPI R1、USM、旧版 PNG |
| `/.well-known/openid-configuration`、`/authorize`、`/oauth/token`、`/device_authorization`、`/userinfo`、`/api/v1/oidc/**` | `oidc` | OIDC 发现、授权、设备码、令牌、用户信息、已授权应用 |
| `/api/yggdrasil/**` | `ygg` | Yggdrasil 认证、会话、角色查询等完整协议表面 |

```mermaid
graph TB
    Client["客户端"] --> Web["Web API<br/>/api/v1/**"]
    Client --> Admin["管理 API<br/>/api/admin/v1/**"]
    Client --> Public["公开 API<br/>/api/public/v1/**"]
    Client --> Legacy["兼容接口<br/>/{player}.json /usm/ /skin/ /cape/"]
    Client --> OIDC["OIDC 端点"]
    Launcher["启动器"] --> Ygg["Yggdrasil<br/>/api/yggdrasil/**"]

    Web --> Store["数据库层 store"]
    Admin --> Store
    Public --> Store
    OIDC --> Store
    Ygg --> Store

    Web --> Textures["纹理存储"]
    Public --> Textures
```

**图示来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)
- [publicapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/publicapi/publicapi.go#L1-L60)
- [provider.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go#L1-L120)
- [http.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L1-L80)

**章节来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)
- [publicapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/publicapi/publicapi.go#L1-L60)
- [provider.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go#L1-L120)
- [http.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L1-L80)

## 核心组件

- **Web API Backend**：挂载所有 `/api/v1/**` 路由，统一使用 JSON 错误体 `{error, message}`，并通过 `currentUser` 解析 Session；请求体被 `maxBody` 限制为 1 MiB。
- **Admin API Backend**：通过 `auth` 中间件校验管理员身份，支持“管理员 Web Session”或 `X-Admin-Token`；同样限制 1 MiB 请求体。
- **Public API Backend**：仅公开只读接口，对 `/api/public/v1/**`、CustomSkinAPI、USM、旧版 PNG 开启跨域响应头。
- **OIDC Provider**：基于 zitadel OIDC 引擎暴露标准端点，同时注入共享客户端、设备码流程和自定义 scope。
- **Yggdrasil Service + API**：实现认证、刷新、验证、登出、加入服务器、hasJoined、角色批量查询；支持 Mojang 官方兜底、同用户名最小间隔、每用户令牌上限、批量查询上限。
- **Rate Limiter**：内存滑动窗口 + 失败锁定，键空间由调用方控制；用于登录、认证、找回密码等场景。

**章节来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)
- [publicapi.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/publicapi/publicapi.go#L1-L60)
- [provider.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go#L1-L120)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/service.go#L1-L120)
- [limiter.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ratelimit/limiter.go#L1-L60)

## 架构总览

```mermaid
sequenceDiagram
    participant Browser as "浏览器"
    participant WebAPI as "Web API"
    participant OIDC as "OIDC Provider"
    participant Ygg as "Yggdrasil API"
    participant DB as "数据库"
    participant Textures as "纹理存储"

    Browser->>WebAPI: POST /api/v1/login
    WebAPI->>DB: 验证账号密码
    DB-->>WebAPI: 用户状态
    WebAPI->>OIDC: 可选：撤销旧授权
    WebAPI-->>Browser: 200 + skin_session Cookie

    Browser->>WebAPI: GET /api/v1/me
    WebAPI->>DB: 读取用户资料
    WebAPI-->>Browser: 200 + profile JSON

    Browser->>OIDC: 发起授权或设备码流程
    OIDC->>DB: 创建/刷新 OIDC 令牌
    OIDC-->>Browser: access_token / refresh_token

    Launcher->>Ygg: authenticate / hasJoined
    Ygg->>DB: 查角色、令牌、会话
    Ygg-->>Launcher: Yggdrasil 协议响应
```

**图示来源**
- [webapi.go:20-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L20-L120)
- [provider.go:60-160](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go#L60-L160)
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L60-L120)

## Web API：玩家端 /api/v1/**

### 通用说明

- 除纹理文件下载外，所有响应均为 JSON。
- 错误体统一为 `{error, message}`，HTTP 状态码反映真实语义（未登录返回 401，冲突返回 409，资源不存在返回 404 等）。
- 需要登录的端点通过 Session Cookie `skin_session` 鉴权。
- 所有请求体最大 1 MiB。
- 安装向导 `/api/v1/setup/**` 只在“数据库为空且未完成初始化”时可用，完成后永久返回 404。

#### 通用错误格式

| 字段 | 含义 |
|---|---|
| `error` | 简短错误标识 |
| `message` | 面向用户的中文提示 |

#### 通用鉴权

| 端点类别 | 鉴权 |
|---|---|
| `/api/v1/register`、`/login`、`/setup/**`、`/site-config`、`/announcement`、`/stats`、`/skinlib` | 匿名或登录均可 |
| `/api/v1/me/**`、`/api/v1/password/**`、`/api/v1/closet/**` | 必须登录 |
| `/api/v1/skinlib/**` 修改类操作 | 必须登录 |
| `/api/v1/union/**` | 必须登录，且 Union 模块启用 |

**章节来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L1-L120)

### 注册与登录

| 项目 | 说明 |
|---|---|
| `POST /api/v1/register` | 注册账号；是否要求邀请码由站点配置和后端默认值决定 |
| `POST /api/v1/login` | 登录，成功后下发 `skin_session` Cookie |
| `POST /api/v1/logout` | 注销 Web Session |
| `GET /api/v1/me` | 获取当前用户资料 |
| `GET /api/v1/me/textures` | 列出当前用户上传的纹理 |
| `POST /api/v1/me/textures` | 上传纹理 |
| `GET /api/v1/me/players` | 列出当前用户角色 |
| `POST /api/v1/me/players` | 创建角色 |
| `PUT /api/v1/me/players/{id}/skin` | 设置角色皮肤 |
| `PUT /api/v1/me/players/{id}/cape` | 设置角色披风 |

- 登录、注册受认证限流保护：IP 滑动窗口 + 同一标识连续失败锁定。
- 注册时若启用邀请码，会校验并消耗邀请码。
- 成功登录后的典型 curl 示例：

```bash
curl -i --request POST \
  --url https://你的站点/api/v1/login \
  --header 'Content-Type: application/json' \
  --data '{"username":"玩家名","password":"密码"}'
```

- JavaScript 示例思路：向 `/api/v1/login` 发送 JSON 请求，处理返回的 `skin_session` Cookie；后续请求自动携带 Cookie。

**章节来源**
- [webapi.go:20-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L20-L120)
- [limiter.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ratelimit/limiter.go#L1-L60)

### 个人资料与账户

| 项目 | 方法 | URL | 请求体 | 行为 |
|---|---|---|---|---|
| 更新资料 | `PUT` | `/api/v1/me/profile` | `{nickname?, email?}` | 昵称需符合 2–24 位字母/数字/下划线/中文规则；邮箱变更会重置邮箱验证状态 |
| 删除账户 | `DELETE` | `/api/v1/me` | `{password}` | 管理员不可自助删除；成功后清除自身 Cookie |
| 设置头像 | `PUT` | `/api/v1/me/avatar` | `{textureId}` | 只能设为自己的 skin，不能是 cape |
| 重置头像 | `DELETE` | `/api/v1/me/avatar` | 无 | 回到默认皮肤 |
| 重命名角色 | `PUT` | `/api/v1/me/players/{id}/name` | 由业务逻辑定义 | 仅限本人角色 |
| 删除角色 | `DELETE` | `/api/v1/me/players/{id}` | 由业务逻辑定义 | 仅限本人角色 |

- 资料更新时，昵称或邮箱重复返回 409。
- 头像只能来自类型为 `skin` 的纹理，否则返回 422。
- 账户删除会级联删除会话、令牌、衣柜、UUID 映射和角色；纹理和管理审计保留。

**章节来源**
- [profile.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/profile.go#L1-L120)

### 衣柜

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 列出衣柜 | `GET` | `/api/v1/me/closet` | 无 | 返回条目 ID、纹理 ID、名称、类型、模型、哈希和预览 URL |
| 添加收藏 | `POST` | `/api/v1/me/closet` | `{textureId, itemName?}` | 幂等添加 |
| 重命名条目 | `PUT` | `/api/v1/me/closet/{id}` | `{itemName}` | 仅改别名 |
| 删除条目 | `DELETE` | `/api/v1/me/closet/{id}` | 无 | 移除收藏 |

- 纹理不存在返回 404。
- 条目不存在返回 404。
- 列表中对缺失哈希的行仍返回空 `url`，便于前端清理脏数据。

**章节来源**
- [closet.go:1-119](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/closet.go#L1-L119)

### 皮肤库

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 列出皮肤库 | `GET` | `/api/v1/skinlib` | 查询参数：`filter`、`keyword`、`uploader`、`sort`、`page` | 匿名可见公开纹理；管理员可查看更多 |
| 点赞 | `POST` | `/api/v1/skinlib/{tid}/like` | 无 | 等价于添加到衣柜，幂等 |
| 取消点赞 | `DELETE` | `/api/v1/skinlib/{tid}/like` | 无 | 从衣柜移除 |
| 修改皮肤元信息 | `PATCH` | `/api/v1/skinlib/{tid}` | `{name?, public?}` | 上传者或管理员可改；名称最长 50 字符 |

- 列表分页默认每页 20 条。
- 返回项包含 `previewURL`，其中带有渲染版本号，用于缓存失效。
- 点赞/取消点赞返回最新点赞数。

**章节来源**
- [skinlib.go:1-172](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/skinlib.go#L1-L172)

### 站点公告与统计

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| 公告 | `GET` | `/api/v1/announcement` | 公开只读；返回 Markdown 原文与服务端消毒后的 HTML |
| 站点统计 | `GET` | `/api/v1/stats` | 站点运行相关统计 |
| 站点能力配置 | `GET` | `/api/v1/site-config` | 返回注册是否需要邀请码、是否启用邮件找回等部署能力 |

**章节来源**
- [webapi.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L60-L120)

### 安装向导

| 项目 | 方法 | URL | 请求体 | 行为 |
|---|---|---|---|---|
| 检查安装状态 | `GET` | `/api/v1/setup/status` | 无 | 返回 `needs_setup` |
| 完成安装 | `POST` | `/api/v1/setup` | `{site_name, base_url, nickname, email, password, player_limit, skin_domains}` | 一次性初始化，完成后永久 404 |

- 安装时昵称必填，密码至少 8 位。
- 若未传邮箱，默认写入 `admin@localhost`。
- 安装会创建管理员账号、写入站点名称、SEO 默认值和 `setup_done`。

**章节来源**
- [setup.go:1-100](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/setup.go#L1-L100)

### 密码管理与找回密码

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 修改密码 | `POST` | `/api/v1/me/password` | `{currentPassword, newPassword}` | 新密码至少 8 位，不能与旧密码相同 |
| 忘记密码 | `POST` | `/api/v1/password/forgot` | `{email}` | 不泄露邮箱是否存在；未配置 SMTP 返回 503 |
| 重置密码 | `POST` | `/api/v1/password/reset` | 由实现定义 | 使用一次性令牌重置 |

- 修改密码后会：
  - 使该用户的所有 Yggdrasil 令牌失效。
  - 触发 OIDC 授权撤销钩子。
  - 关闭其他 Web Session，但当前会话保留。
- 找回密码采用防枚举设计：无论邮箱是否存在，都返回相同成功形状；实际区别在于是否发送邮件。
- 重置令牌为 32 字节随机数 hex 编码，只存 SHA-256，TTL 30 分钟，单次消费。

```mermaid
flowchart TD
    Start["收到 forgot 请求"] --> Validate["校验邮箱格式"]
    Validate --> RateLimit{"限流通过？"}
    RateLimit -->|否| TooMany["返回 429"]
    RateLimit -->|是| CheckSMTP{"SMTP 已配置？"}
    CheckSMTP -->|否| Unavailable["返回 503"]
    CheckSMTP -->|是| Lookup["查找用户"]
    Lookup --> Found{"找到用户？"}
    Found -->|否| OkUnknown["返回 200 {ok:true}"]
    Found -->|是| CreateToken["生成一次性令牌"]
    CreateToken --> SendMail{"邮件发送成功？"}
    SendMail -->|是| OkSent["返回 200 {ok:true}"]
    SendMail -->|否| OkUnknown
```

**图示来源**
- [password.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/password.go#L1-L200)

**章节来源**
- [password.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/password.go#L1-L200)

### Union 用户端

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 查看成员站列表 | `GET` | `/api/v1/union/servers` | 无 | 返回站列表与版本 |
| 查看角色详情 | `GET` | `/api/v1/union/detail` | 查询参数 `uuid` | 仅允许查看自己拥有的角色 |
| 查看待绑定名称 | `GET` | `/api/v1/union/unmapped` | 查询参数 `name` | 用于 bindto 选择 |
| 绑定本地 UUID | `POST` | `/api/v1/union/bind` | `{uuid}` | 返回 hub 下发的临时 token |
| 用 token 绑定 | `POST` | `/api/v1/union/bindto` | `{uuid, token}` | 使用 hub 侧生成的绑定码 |
| 解绑 | `POST` | `/api/v1/union/unbind` | 由实现定义 | 断开本地与 hub 的角色关联 |
| UUID 重映射 | `POST` | `/api/v1/union/remapuuid` | 由实现定义 | 修复 UUID 不一致问题 |

- 如果 Union 模块未启用，所有 `/api/v1/union/**` 返回 404。
- 目标 UUID 必须属于当前登录用户，否则返回 403。
- hub 侧错误通常映射为 502，表示“联盟服务暂不可用”。

**章节来源**
- [union_user.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/union_user.go#L1-L200)

## 管理 API：/api/admin/**

### 通用说明

- 所有 `/api/admin/v1/**` 端点都需要管理员鉴权。
- 鉴权方式二选一：
  - 管理员 Web Session：普通管理员登录后访问管理面板即可。
  - `X-Admin-Token`：机器/API 回退通道，对应环境变量 `SKIN_ADMIN_TOKEN`。
- 非管理员 Session 或错误的 Token 返回 403。
- 所有管理请求体最大 1 MiB。

#### 管理鉴权流程图

```mermaid
flowchart TD
    Req["收到 /api/admin/v1/* 请求"] --> CheckHeader{"存在 X-Admin-Token？"}
    CheckHeader -->|是| Compare["常量时间比较 SKIN_ADMIN_TOKEN"]
    Compare --> Match{"匹配？"}
    Match -->|是| Allow["放行，审计 actor 为系统"]
    Match -->|否| Forbidden["返回 403"]
    CheckHeader -->|否| SessionCheck["解析 skin_session 并校验管理员权限"]
    SessionCheck --> AdminOK{"是管理员？"}
    AdminOK -->|是| Allow
    AdminOK -->|否| Forbidden
```

**图示来源**
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)

**章节来源**
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)

### 概览、状态与审计

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| 概览 | `GET` | `/api/admin/v1/overview` | 面板头部统计 |
| 状态 | `GET` | `/api/admin/v1/status` | 版本、运行时信息 |
| 审计日志 | `GET` | `/api/admin/v1/audit` | 管理操作审计 |
| 访问日志 | `GET` | `/api/admin/v1/access-logs` | Web 登录、启动器登录、联盟通信日志 |

**章节来源**
- [adminapi.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L60-L120)

### 用户管理

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 列出用户 | `GET` | `/api/admin/v1/users` | 查询参数由实现定义 | 用户列表 |
| 强制重置密码 | `POST` | `/api/admin/v1/users/{id}/password` | `{password}` | 密码至少 8 位；触发令牌撤销与 OIDC 撤销 |
| 设置邮箱 | `PUT` | `/api/admin/v1/users/{id}/email` | `{email}` | 支持清空邮箱 |
| 设置昵称 | `PUT` | `/api/admin/v1/users/{id}/nickname` | `{nickname}` | 与注册规则一致 |
| 设置邮箱验证状态 | `PUT` | `/api/admin/v1/users/{id}/verification` | 由实现定义 | 管理邮箱验证标志 |
| 设置权限 | `PUT` | `/api/admin/v1/users/{id}/permission` | 由实现定义 | 禁止机器 Token 直接修改权限 |
| 删除用户 | `DELETE` | `/api/admin/v1/users/{id}` | 无 | uid 1 与超级管理员不可删除 |

- 内联编辑遵循“禁止修改自己、只能操作权限严格低于自己的账号”规则。
- 机器 Token 作为 operator fallback 可绕过身份守卫，但权限端点拒绝机器 Token。
- 删除用户会捕获角色 UUID 与名称，用于 Union 生命周期通知。

**章节来源**
- [usermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/usermgmt.go#L1-L200)

### 玩家管理

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 列出玩家 | `GET` | `/api/admin/v1/players` | 查询参数：`q`、`page`、`uid` | 默认每页 50 |
| 重命名玩家 | `PUT` | `/api/admin/v1/players/{pid}/name` | `{name}` | 校验规则与用户侧一致 |
| 转移所有者 | `PUT` | `/api/admin/v1/players/{pid}/owner` | `{uid}` | 原拥有者 Yggdrasil 令牌失效 |
| 设置材质 | `PUT` | `/api/admin/v1/players/{pid}/textures` | `{type, textureId}` | type 为 `skin` 或 `cape` |
| 删除玩家 | `DELETE` | `/api/admin/v1/players/{pid}` | 无 | 删除角色及选择记录，纹理保留 |

- 重命名后执行 UUID 零漂移断言：改名前后 UUID 必须一致。
- 转移所有者会撤销旧拥有者的令牌，因为启动器的角色选择可能指向该角色。

**章节来源**
- [playermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/playermgmt.go#L1-L200)

### 设置管理

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| 获取设置 | `GET` | `/api/admin/v1/settings` | 返回白名单内的设置项，包含 key、value、默认值、是否重启生效、分组与描述 |
| 修改设置 | `PUT` | `/api/admin/v1/settings` | `{key, value}` | 仅允许白名单中的 key |

关键设置分类：

| 分组 | 代表设置 | 生效方式 |
|---|---|---|
| basic | `site_name`、`server_name`、`site_url`、`announcement` | 部分需重启 |
| register | `invite_required`、`require_verification`、`regs_per_ip` | 立即生效 |
| mail | `smtp_host`、`smtp_port`、`smtp_user`、`smtp_pass`、`smtp_from` | 立即生效 |
| security | `rate_limit_auth`、`login_fail_limit` | 重启生效 |
| ygg | `skin_domains`、`ygg_token_expire_1`、`ygg_token_expire_2`、`ygg_tokens_limit`、`ygg_search_profile_max`、`ygg_rate_limit`、`ygg_mojang_fallback` | 热开关较多 |
| texture | `max_upload_file_size`、`player_name_rule`、正则与长度限制 | 立即生效 |
| union | `union_enabled`、`union_api_root`、`union_member_key`、OAuth2 与密钥相关选项 | 热切换或重启 |

**章节来源**
- [settings.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L1-L200)

### 邀请码管理

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 列出邀请码 | `GET` | `/api/admin/v1/invitation-codes` | 无 | 返回 free 与 used 列表 |
| 生成邀请码 | `POST` | `/api/admin/v1/invitation-codes` | `{amount, description}` | amount 1–1000 |
| 编辑邀请码 | `PUT` | `/api/admin/v1/invitation-codes` | `{id, description}` | 修改描述 |

**章节来源**
- [invitation.go:1-78](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/invitation.go#L1-L78)

### Union 管理

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| Union 状态 | `GET` | `/api/admin/v1/union/status` | 签名密钥指纹、版本等 |
| 恢复轮换 | `POST` | `/api/admin/v1/union/rotation/resume` | 解除每日轮换暂停 |
| 更新密钥 | `POST` | `/api/admin/v1/union/ops/key-update` | 拉取并切换 hub 密钥 |
| 更新服务器列表 | `POST` | `/api/admin/v1/union/ops/serverlist` | 拉取成员站点列表 |
| 同步角色数据 | `POST` | `/api/admin/v1/union/ops/roster-sync` | 推送完整本地角色列表 |
| 自助诊断 | `POST` | `/api/admin/v1/union/ops/diagnose` | 连通性与版本探测 |
| 黑名单查询 | `GET` | `/api/admin/v1/union/blacklist` | 透传 hub 查询参数 |
| 添加黑名单 | `POST` | `/api/admin/v1/union/blacklist` | `{email, reason}` |
| 释放黑名单 | `PUT` | `/api/admin/v1/union/blacklist/{id}/invalidate` | 释放但不删除记录 |
| 删除黑名单 | `DELETE` | `/api/admin/v1/union/blacklist/{id}` | 不可逆删除 |

- 如果 Union 依赖未注入或模块关闭，这些路由返回 404。
- 黑名单 proxy 透传 hub 的状态码与响应体。

**章节来源**
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/union.go#L1-L200)

### 外观与 SEO

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| SEO 设置 | `GET` | `/api/admin/v1/seo` | 读取 SEO 配置 |
| SEO 一键填充 | `POST` | `/api/admin/v1/seo/oneclick` | 预览默认值，不保存 |
| 保存 SEO | `POST` | `/api/admin/v1/seo` | 保存 SEO 配置 |
| 外观设置 | `GET` | `/api/admin/v1/appearance` | 读取自定义 CSS/JS 与主题 |
| 保存外观 | `POST` | `/api/admin/v1/appearance` | 保存外观配置 |
| 主题列表 | `GET` | `/api/admin/v1/themes` | 列出可用主题包 |

**章节来源**
- [appearance.go:1-74](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/appearance.go#L1-L74)

## 公开 API：/api/public/v1/**、CustomSkinAPI、USM、旧版 PNG

### 公开玩家 API

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| 按名称查询 | `GET` | `/api/public/v1/players/byname/{name}` | 返回公开玩家信息 |
| 按 UUID 查询 | `GET` | `/api/public/v1/players/byuuid/{uuid}` | 返回公开玩家信息 |

响应体包含 `id`、`name`、`skins.default` 或 `skins.slim`、可选 `cape`。

### CustomSkinAPI R1

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| 根路径兼容 | `GET`、`HEAD` | `/{player}.json` | 返回 `username`、`skins`、可选 `cape` |

- 当挂载在站点根路径时，优先匹配 `/{player}.json`，其余交给 SPA。
- 找不到玩家返回 404。
- 该接口是公开只读的，适合现有插件和服务官网集成。

### USM 与旧版 PNG

| 项目 | 方法 | URL | 说明 |
|---|---|---|---|
| USM | `GET` | `/usm/{player}.json` | 兼容 USM 客户端 |
| 皮肤 PNG | `GET` | `/skin/{player}.png` | 输出原始皮肤 PNG |
| 披风 PNG | `GET` | `/cape/{player}.png` | 输出原始披风 PNG |

- 公开接口统一设置 `Access-Control-Allow-Origin: *`。
- `OPTIONS` 请求返回 204。

**章节来源**
- [publicapi.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/publicapi/publicapi.go#L1-L200)

## OIDC 端点

### 支持的端点

| 端点 | 方法 | 用途 | 鉴权 |
|---|---|---|---|
| `/.well-known/openid-configuration` | `GET` | OIDC 发现文档 | 匿名 |
| `/authorize` | `GET`、`POST` | 授权请求 | 匿名用户 |
| `/oauth/token` | `POST` | 获取/刷新令牌 | 客户端凭证或 none |
| `/oauth/introspect` | `POST` | 令牌检视 | 客户端凭证 |
| `/authorize/callback` | `GET` | 授权回调 | 匿名用户 |
| `/revoke` | `POST` | 撤销令牌 | 客户端凭证 |
| `/end_session` | `GET`、`POST` | 结束会话 | 匿名用户 |
| `/keys` | `GET` | JWK 公钥 | 匿名 |
| `/device_authorization` | `POST` | 设备码流程 | 匿名 |
| `/userinfo` | `GET` | 用户信息 | Bearer token |
| `/yggc/userinfo` | `GET` | 兼容 userinfo | Bearer token |
| `/device.html` | `GET` | 设备码确认页面 | 匿名 |
| `/api/v1/oidc/tokens` | `GET` | 查看已授权应用 | 已登录用户 |
| `/api/v1/oidc/tokens/revoke` | `POST` | 撤销授权 | 已登录用户 |

### Discovery 文档

Discovery 文档注入以下额外字段：

| 字段 | 含义 |
|---|---|
| `shared_client_id` | 启动器共享客户端 ID |
| `id_token_signing_alg_values_supported` | 支持 RS256 |
| `scopes_supported` | 包含 `openid`、`profile`、`email`、`offline_access`、`Yggdrasil.PlayerProfiles.Read`、`Yggdrasil.PlayerProfiles.Select`、`Yggdrasil.Server.Join` |
| `claims_supported` | 包含 `sub`、`iss`、`aud`、`exp`、`iat`、`auth_time`、`sid`、`email`、`email_verified`、`nickname`、`picture`、`selectedProfile`、`availableProfiles` |
| `authorization_response_iss_parameter_supported` | true |
| `token_endpoint_auth_methods_supported` | `client_secret_post`、`none` |
| `response_modes_supported` | `form_post`、`fragment`、`query` |

### 设备码流程

设备码流程用于启动器免密登录：

1. 客户端调用 `/device_authorization` 获取 `device_code`、`user_code`、`verification_uri`、`interval`。
2. 用户在 `/device.html` 上确认授权。
3. 客户端轮询 `/oauth/token` 获取 access_token 和 refresh_token。
4. 用户可在 `/api/v1/oidc/tokens/revoke` 撤销单个或全部授权。

```mermaid
sequenceDiagram
    participant Launcher as "启动器"
    participant OIDC as "OIDC Provider"
    participant User as "浏览器用户"
    participant Store as "数据库"

    Launcher->>OIDC: POST /device_authorization
    OIDC-->>Launcher: device_code, user_code, verification_uri
    User->>OIDC: GET /device.html 确认授权
    Launcher->>OIDC: POST /oauth/token (device_code)
    OIDC->>Store: 写入/刷新令牌
    OIDC-->>Launcher: access_token, refresh_token
    Launcher->>OIDC: GET /userinfo (Bearer)
    OIDC-->>Launcher: 用户信息
```

**图示来源**
- [provider.go:1-160](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go#L1-L160)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/userapi.go#L1-L110)

### 已授权应用管理

| 项目 | 方法 | URL | 请求体 | 说明 |
|---|---|---|---|---|
| 列出令牌 | `GET` | `/api/v1/oidc/tokens` | 无 | 返回活跃的非过期 access_token 条目 |
| 撤销授权 | `POST` | `/api/v1/oidc/tokens/revoke` | `{jti}` 或 `{all: true}` | 撤销指定 jti 或全部授权 |

- 撤销单个 jti 会同时撤销该 client 的 refresh token。
- 撤销全部会尝试撤销 access_token 和 refresh_token。
- 撤销操作会记录审计事件。

**章节来源**
- [provider.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/provider.go#L1-L200)
- [userapi.go:1-110](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/oidc/userapi.go#L1-L110)

## Yggdrasil：/api/yggdrasil/**

### 端点清单

| 方法 | URL | 说明 |
|---|---|---|
| `GET` | `/api/yggdrasil` | 元数据 |
| `POST` | `/api/yggdrasil/authserver/authenticate` | 认证 |
| `POST` | `/api/yggdrasil/authserver/refresh` | 刷新令牌 |
| `POST` | `/api/yggdrasil/authserver/validate` | 验证令牌 |
| `POST` | `/api/yggdrasil/authserver/invalidate` | 使令牌失效 |
| `POST` | `/api/yggdrasil/authserver/signout` | 登出 |
| `POST` | `/api/yggdrasil/sessionserver/session/minecraft/join` | 加入服务器 |
| `GET` | `/api/yggdrasil/sessionserver/session/minecraft/hasJoined` | 查询是否已加入 |
| `GET` | `/api/yggdrasil/sessionserver/session/minecraft/profile/{uuid}` | 查询角色 |
| `POST` | `/api/yggdrasil/api/profiles/minecraft` | 批量角色查询 |
| `GET` | `/api/yggdrasil/api/users/profiles/minecraft/{name}` | 按名称查询角色 |

### 元数据

- 元数据返回 `meta.serverName`、`implementationName`、`implementationVersion`、`links.homepage`、`links.register`。
- 特征包含 `feature.non_email_login`，并在启用 OIDC 时包含 `feature.openid_configuration_url`。
- 返回 `signaturePublickey`，格式为 PEM。
- 返回 `skinDomains`，包括配置域名、Union 成员主机、站点地址主机和请求主机。
- 响应头包含 `X-Authlib-Injector-API-Location` 和跨域头。

### 认证流程

```mermaid
flowchart TD
    Start["authenticate 请求"] --> CheckJSON{"Content-Type 是 JSON？"}
    CheckJSON -->|否| Unsupported["200 + UnsupportedMediaType"]
    CheckJSON -->|是| Limit["检查认证限流"]
    Limit --> Allowed{"允许？"}
    Allowed -->|否| Throttled["429 或锁定"]
    Allowed -->|是| Verify["验证用户名/密码"]
    Verify --> Valid{"有效？"}
    Valid -->|否| BadCredentials["403 invalid credentials"]
    Valid -->|是| Issue["签发 access_token / client_token"]
    Issue --> Done["返回 Yggdrasil 令牌对象"]
```

**图示来源**
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L120-L200)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/service.go#L1-L120)

### 重要行为

- 认证失败返回 403，而不是 200。
- 非 JSON 请求体会得到 200 + 错误体，以兼容旧客户端。
- join/hasJoined 的会话 TTL 为 120 秒，遵循历史部署行为。
- 同名认证有最小间隔保护。
- 每用户令牌数量可配置，超限淘汰最旧令牌。
- 批量角色查询默认最多 5，可通过设置调整到 1–100。
- 如果启用 Mojang 官方兜底，本地未命中时会先查询官方 sessionserver。

**章节来源**
- [http.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L1-L200)
- [service.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/service.go#L1-L120)

## 鉴权方式与权限模型

### 鉴权矩阵

| 访问面 | 鉴权方式 | 适用场景 |
|---|---|---|
| Web API `/api/v1/**` | Session Cookie `skin_session` | 玩家端操作 |
| 管理 API `/api/admin/v1/**` | 管理员 Session 或 `X-Admin-Token` | 站长管理 |
| 公开 API `/api/public/v1/**`、CustomSkinAPI、USM、PNG | 匿名 | 公开只读 |
| OIDC 端点 | 匿名、Bearer token、客户端凭证 | 启动器与第三方应用 |
| Yggdrasil `/api/yggdrasil/**` | 用户名+密码、access_token | Minecraft 启动器 |

### 权限层次

| 权限 | 含义 |
|---|---|
| 普通用户 | 管理自己的角色、纹理、衣柜、皮肤库、资料 |
| 管理员 | 通过 Web Session 访问管理面板 |
| 超级管理员 | permission ≥ 2，不可被删除 |
| UID 1 | 迁移兼容保护，不可删除 |
| 机器 Token | 通过 `X-Admin-Token` 进入，审计 actor 为 0 |

**章节来源**
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)
- [usermgmt.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/usermgmt.go#L1-L200)

## 限流、封禁与安全防护

### 限流机制

- 登录、注册、认证、找回密码等端点使用滑动窗口 + 失败锁定。
- IP 维度限制请求频率。
- 账号维度限制连续失败次数。
- 失败不会锁定 IP，避免共享 NAT 误伤。
- 解锁时间由 `Retry-After` 相关逻辑驱动。

| 层 | 作用 | 键空间 |
|---|---|---|
| 滑动窗口 | 防止资源滥用 | `ip:<IP>` |
| 失败锁定 | 防止密码猜测 | `identifier:<用户名或邮箱>` |
| 找回密码 | 双维度限流 | `pwf-ip:<IP>`、`pwf-mail:<邮箱>` |
| Yggdrasil | 同用户名最小间隔 | 用户名 |

**章节来源**
- [limiter.go:1-187](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ratelimit/limiter.go#L1-L187)
- [password.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/password.go#L1-L200)
- [service.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/service.go#L120-L200)

### 封禁

根据 README，封禁执行面包括三层：

| 层级 | 说明 |
|---|---|
| 登录封禁 | 阻止登录流程 |
| 认证封禁 | 阻止 Yggdrasil 认证 |
| hasJoined 封禁 | 阻止加入服务器 |

具体实现位于认证与会话相关路径，但 API 文档应关注：异常封禁场景下客户端应看到明确的错误状态，而不是静默失败。

**章节来源**
- [README.md:1-146](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/README.md#L1-L146)

### CSRF 与 XSS 防护

- Web API 使用 Session Cookie，建议部署在 HTTPS 并通过反向代理透传 `X-Forwarded-Proto`。
- 管理 API 支持机器 Token，应避免将 `X-Admin-Token` 暴露给浏览器脚本。
- 公告支持 Markdown 源文本，服务端进行双层消毒；前端渲染也应有 DOMPurify 等防护。
- 公开接口开启跨域，但仅限 GET/OPTIONS，写操作仍在鉴权路径之后。

**章节来源**
- [webapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L1-L120)
- [adminapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L1-L120)
- [publicapi.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/publicapi/publicapi.go#L1-L120)

## 版本策略与向后兼容承诺

### 版本策略

- 当前发布版本为 v0.1.0。
- Web API 使用 `/api/v1/**` 前缀，体现显式版本。
- 公开兼容接口如 CustomSkinAPI、USM、legacy PNG 不以 `/api/v1` 形式出现，而是为了兼容既有客户端。
- OIDC 端点使用标准 OIDC 路径，并由 discovery 文档描述能力。
- Yggdrasil 端点保持协议级别兼容，不允许随意改变 wire 格式。

### 向后兼容承诺

仓库明确声明以下改动前必须保证契约不变：

1. `/api/yggdrasil/**` 全路径原语义：204 清单、错误体 `{error, errorMessage}`、毫秒时间戳、PEM 严格格式。
2. 玩家 UUID 零漂移：OfflinePlayer md5 变体，改名不重算。
3. 持久化数据与 blessing-skin-server 存储约定同构可直迁。
4. `internal/union` wire 契约与 `internal/plugin` hook 合约冻结。

此外，Yggdrasil 错误体与普通 Web API 错误体不同：前者是 legacy shape，后者是 `{error, message}`。这种差异是有意保留的兼容性边界。

**章节来源**
- [README.md:100-146](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/README.md#L100-L146)
- [webapi.go:1-20](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L1-L20)
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L120-L200)

## 性能特性

根据 README 的生产实测：

- 落地页约 600 RPS。
- 纹理分发约 5182 RPS。
- Yggdrasil 元数据约 2365 RPS。
- 全程零错误。

服务端还实现多项优化：

- Union 服务器列表 60 秒缓存。
- 纹理预览 URL 附带渲染版本号，支持一年缓存。
- Yggdrasil 同用户名认证最小间隔。
- 每用户令牌上限与批量查询上限。
- 请求体统一限制为 1 MiB。

**章节来源**
- [README.md:60-100](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/README.md#L60-L100)
- [union_user.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/union_user.go#L1-L80)
- [skinlib.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/skinlib.go#L1-L120)
- [service.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/service.go#L120-L200)

## 调试指南

### 浏览器开发者工具

- 打开 Network 面板，过滤 `/api/v1`、`/api/admin`、`/api/public`、`/api/yggdrasil`、`/authorize`、`/oauth/token`。
- 检查请求头中的 `Content-Type`、`Cookie`、`Authorization`、`X-Admin-Token`。
- 检查响应状态码和 JSON 响应体。
- 对于 Yggdrasil 请求，注意 204 是正常“未找到/已完成”信号，不是网络错误。

### curl 抓包

常用示例：

```bash
# 查看站点能力
curl -i https://你的站点/api/v1/site-config

# 查看管理员设置
curl -i -H 'X-Admin-Token: 你的管理令牌' \
  https://你的站点/api/admin/v1/settings

# 查看 Yggdrasil 元数据
curl -i https://你的站点/api/yggdrasil

# 查看 OIDC 发现
curl -i https://你的站点/.well-known/openid-configuration
```

### 日志关联

- 管理面板可查看访问日志、通信日志和操作审计。
- Web 登录、注册、Union 入站流量会写入访问日志。
- Yggdrasil authenticate、refresh、validate、join、hasJoined、profile 等流量也会记录。
- 日志中通常包含 IP、User-Agent、请求路径、状态码和处理结果。
- 排查问题时，优先关联用户 UID、角色 UUID、Session、access_token 和 admin actor。

**章节来源**
- [adminapi.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L60-L120)
- [webapi.go:20-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L20-L120)
- [http.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L60-L120)

## 故障排查

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| 管理 API 返回 403 | `X-Admin-Token` 错误或没有管理员 Session | 检查环境变量、请求头、管理员权限 |
| 找回密码返回 503 | SMTP 未配置或发件人缺失 | 检查 `smtp_host`、`smtp_user` 或 `smtp_from` |
| Union 端点返回 404 | Union 模块未启用 | 检查 `union_enabled` 和依赖注入 |
| Yggdrasil 返回 204 | 角色或会话不存在，属于预期行为 | 不要把它当作网络错误 |
| 认证频繁 429 | 触发滑动窗口或失败锁定 | 检查 IP、用户名限流设置 |
| 皮肤预览缓存旧图 | 渲染版本未变化 | 确保渲染器版本或 URL 变更 |
| 管理员无法删除账号 | 目标是 uid 1、超级管理员或权限不低于操作者 | 检查权限和目标用户 |
| 角色改名后 UUID 变化 | 触发零漂移保护 | 这是严重回归，不应发生 |

**章节来源**
- [adminapi.go:100-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/adminapi.go#L100-L200)
- [password.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/password.go#L1-L200)
- [union_user.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/union_user.go#L1-L120)
- [http.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/ygg/http.go#L120-L200)
- [playermgmt.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/playermgmt.go#L1-L120)

## 结论

SkinNexus 的 API 体系按访问面清晰分层：玩家端 Web API、管理 API、公开只读 API、OIDC 端点和 Yggdrasil 协议端点各自负责不同的使用者群体。它既提供现代化的 OAuth/OIDC 免密登录和站点管理能力，又严格保持 Yggdrasil、blessing-skin-server 数据和 Union wire 契约的向后兼容。

对客户端开发者而言，最重要的实践是：

- 区分 Session、OIDC Bearer、`X-Admin-Token` 和匿名访问。
- 正确处理 204、401、403、404、409、422、429、502、503。
- 尊重 Yggdrasil 的错误体和语义。
- 使用管理 API 前确认反向代理安全地传递了 `X-Forwarded-Proto` 与 `X-Forwarded-For`。
- 在生产环境保护签名密钥和管理令牌，并开启审计与访问日志以便排错。
