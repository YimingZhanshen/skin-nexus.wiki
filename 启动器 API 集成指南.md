# 启动器 API 集成指南

**本文引用的文件**
- [docs/launcher-api.md](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md)
- [server/internal/plugin/contract.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/contract.go)
- [server/internal/plugin/routes.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go)
- [server/internal/plugin/events_bridge.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/events_bridge.go)
- [server/internal/plugin/runtime_goja.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/runtime_goja.go)
- [server/internal/plugin/hostinfo.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/hostinfo.go)
- [server/cmd/skin-nexus/server.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/server.go)
- [web/src/pluginUI.js](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/web/src/pluginUI.js)
- [examples/plugins/hello-world/index.js](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-world/index.js)
- [examples/plugins/hello-world/plugin.json](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-world/plugin.json)
- [examples/plugins/hello-ui/plugin.json](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-ui/plugin.json)
- [examples/plugins/hello-ui/ui/hello.html](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-ui/ui/hello.html)

## 目录

1. [引言](#引言)
2. [项目结构与定位](#项目结构与定位)
3. [核心组件与职责](#核心组件与职责)
4. [架构总览](#架构总览)
5. [启动器登录与鉴权流程](#启动器登录与鉴权流程)
6. [插件路由与请求处理](#插件路由与请求处理)
7. [宿主能力与插件发现](#宿主能力与插件发现)
8. [错误、限流与安全边界](#错误限流与安全边界)
9. [性能与超时控制](#性能与超时控制)
10. [故障排查](#故障排查)
11. [结论](#结论)

## 引言

本指南面向需要对接 SkinNexus 桌面启动器的开发者。SkinNexus 通过“插件”机制对外暴露统一入口，官方 `launcher-api` 插件提供面向启动器的账号、角色、外观和纹理库接口；文档中所述基址为 `/api/plugins/launcher-api/v1`。

启动器不直接依赖皮肤站内部实现细节：它只调用规范定义的固定路径，并通过 `Authorization: Bearer <token>` 传递 Yggdrasil 或 OIDC 令牌。后端由插件框架完成路由、鉴权、限流、日志与资源隔离，从而让启动器在下游复刻站上也能使用相同地址访问。

## 项目结构与定位

从仓库结构看，启动器相关能力分布在三层：

| 层级 | 位置 | 作用 |
|---|---|---|
| 公开规范 | `docs/launcher-api.md` | 定义启动器端点的基址、认证方式、错误语义与服务端要求 |
| 插件运行时 | `server/internal/plugin/*` | 加载 JavaScript 插件、注册钩子、执行 HTTP 路由、桥接事件与守卫 |
| 前端 UI 辅助 | `web/src/pluginUI.js` | 向站点前端暴露已安装插件的元数据、插槽、能力和国际化 |

```mermaid
graph TB
    Launcher["桌面启动器"] --> PluginAPI["launcher-api 插件<br/>/api/plugins/launcher-api/v1"]
    PluginAPI --> Framework["插件框架<br/>路由、鉴权、限流"]
    Framework --> Account["账户服务"]
    Framework --> Player["角色服务"]
    Framework --> Texture["纹理服务"]
    Framework --> Store["持久化存储"]
    SPA["站点前端"] --> PluginUI["插件 UI 注册表"]
    PluginUI --> HostInfo["宿主能力快照"]
```

**图示来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)
- [web/src/pluginUI.js:1-90](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/web/src/pluginUI.js#L1-L90)

本节未直接分析具体代码片段，因此无“章节来源”。

## 核心组件与职责

### 启动器 API 契约

`launcher-api` 是官方插件，其对外行为由 `docs/launcher-api.md` 描述：

- 基址：`https://<站点>/api/plugins/launcher-api/v1`
- 元信息端点 `GET <基址>/meta` 公开
- 其他端点要求 `Authorization: Bearer <access_token>`
- 错误体统一包含稳定错误码与人类可读消息
- 限流返回 `429` 并附带 `Retry-After`

该文档同时明确启动器应支持的账号、角色、外观、纹理与皮肤库能力，以及服务端最低版本与权限要求。

**章节来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)

### 插件契约与权限模型

插件契约定义在 `server/internal/plugin/contract.go`：

- `Manifest` 描述插件名、版本、钩子版本、入口脚本、权限、最小服务器版本、配置、存储、路由、UI、网络、任务等元数据
- 权限是声明式字符串，例如 `http:routes:bearer`、`account:read`、`players:read`、`players:write`、`textures:read`、`textures:write`
- 路由按层级划分：`public`、`session`、`admin`、`superadmin`、`bearer`
- `BearerResolver` 将 `Authorization: Bearer` 令牌解析为安全身份，不能信任客户端传入的用户 ID
- `HookBus` 暴露钩子订阅与路由注册接口，供 Go 侧扩展点使用

```mermaid
classDiagram
    class Manifest {
        +string name
        +string version
        +int hookApi
        +string[] permissions
        +string entrypoint
        +string minServer
        +RouteSpec[] routes
        +UISpec ui
        +NetSpec net
        +JobSpec[] jobs
    }

    class RouteTier {
        <<enumeration>>
        public
        session
        admin
        superadmin
        bearer
    }

    class BearerResolver {
        +ResolveBearer(ctx, token) SessionIdentity
    }

    class HookBus {
        +OnUserProfileFilter(fn, opts) error
        +OnTextureURLFilter(fn, opts) error
        +OnTextureUploaded(fn, opts) error
        +OnUserLifecycle(fn, opts) error
        +OnAuthPhase(fn, opts) error
        +OnAvatarFilter(fn, opts) error
        +RegisterRoute(registration) error
    }

    Manifest --> RouteTier : "声明路由层级"
    HookBus --> RouteTier : "约束路由策略"
    BearerResolver --> SessionIdentity : "解析令牌身份"
```

**图示来源**
- [server/internal/plugin/contract.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/contract.go#L1-L120)
- [server/internal/plugin/contract.go:121-235](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/contract.go#L121-L235)

**章节来源**
- [server/internal/plugin/contract.go:1-235](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/contract.go#L1-L235)

### 插件运行时与全局对象

Goja 运行时位于 `server/internal/plugin/runtime_goja.go`，负责：

- 读取插件入口脚本并运行
- 向插件暴露全局 `skin` 对象
- 管理钩子、路由、配置、KV 存储、出站网络、定时任务
- 对每个钩子和路由调用施加超时保护
- 记录插件调用次数、错误数、超时数和路由调用数

插件可见的全局对象包括：

| 名称 | 用途 |
|---|---|
| `skin.hooks` | 注册钩子，如用户资料过滤、纹理 URL 过滤、上传事件、生命周期事件、认证阶段事件、头像过滤 |
| `skin.route` | 注册插件贡献的路由 |
| `skin.log` | 写入插件日志 |
| `skin.config` | 读取插件配置 |
| `skin.store` | 键值与文档存储（需相应权限） |
| `skin.host.info()` | 获取宿主版本、钩子版本、能力列表、已安装插件与插槽 |

示例插件展示了最小可用形态：零权限插件只需 `index.js` 和 `plugin.json`，并在加载时输出日志。

**章节来源**
- [server/internal/plugin/runtime_goja.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/runtime_goja.go#L1-L200)
- [examples/plugins/hello-world/index.js:1-1](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-world/index.js#L1-L1)
- [examples/plugins/hello-world/plugin.json:1-8](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-world/plugin.json#L1-L8)

### 事件与守卫

事件与守卫桥接位于 `server/internal/plugin/events_bridge.go`：

- 已知事件包括用户注册、登录、删除，角色增删改，个人资料更新，纹理上传删除等
- 守卫用于拦截用户注册、登录、加入、资料更新、角色改名、纹理上传删除等操作
- 守卫可返回布尔值或带 `allow`、`message`、`code` 的对象
- 守卫默认失败关闭，可通过选项改为失败放行
- 未知事件或守卫类型会在插件加载阶段报错

```mermaid
flowchart TD
    Start["宿主触发事件"] --> CheckKnown{"是否已知事件？"}
    CheckKnown -->|否| Reject["拒绝注册或忽略"]
    CheckKnown -->|是| FindHandlers["查找已注册处理器"]
    FindHandlers --> Execute["逐个执行并限制超时"]
    Execute --> Record["记录错误但不影响主流程"]
    Record --> End["继续业务逻辑"]
```

**图示来源**
- [server/internal/plugin/events_bridge.go:1-164](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/events_bridge.go#L1-L164)

**章节来源**
- [server/internal/plugin/events_bridge.go:1-164](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/events_bridge.go#L1-L164)

## 架构总览

从请求进入站点到返回响应，主要经过以下阶段：

```mermaid
sequenceDiagram
    participant L as "启动器"
    participant S as "HTTP 服务器"
    participant P as "launcher-api 插件"
    participant F as "插件框架"
    participant A as "账户与角色服务"
    participant T as "纹理服务"

    L->>S: GET /api/plugins/launcher-api/v1/meta
    S->>F: 匹配插件与路由
    F-->>L: 公开元信息

    L->>S: 后续端点 + Authorization: Bearer
    S->>F: 验证 Bearer 令牌
    F->>P: 调用插件路由处理器
    P->>A: 查询账号/角色
    P->>T: 查询或上传纹理
    A-->>P: 返回业务数据
    T-->>P: 返回纹理结果
    P-->>F: JSON 响应
    F-->>L: 标准化错误或成功响应
```

**图示来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)

本节重点描述端到端交互，不直接引用某段源码内容，因此无“章节来源”。

## 启动器登录与鉴权流程

### 推荐流程

根据公开规范，启动器应按以下步骤操作：

1. 使用现有的 Yggdrasil Connect OIDC 设备码流程取得 `access_token`，scope 至少包含 openid、offline_access 及 Yggdrasil 玩家与加入服务器所需范围；或直接复用密码登录获得的 Yggdrasil `accessToken`。
2. 先调用 `GET <基址>/meta` 探测站点是否安装并启用 `launcher-api` 插件。
3. 如果返回 404，启动器应回退到浏览器认证路径。
4. 之后所有非元信息请求携带 `Authorization: Bearer <access_token>`，不使用 Cookie 或 CSRF。
5. 收到 `401` 时刷新令牌或重新认证；改名或删除角色后旧游戏令牌可能失效，需要刷新。

### 后端鉴权实现

后端插件路由层对 `bearer` 层级路由执行严格校验：

- 若未配置 Bearer 解析器，返回服务不可用
- 缺少 `Authorization` 头返回未授权
- 非 `Bearer` 方案或空令牌返回无效令牌
- 令牌长度超过上限返回无效令牌
- 解析结果为空或用户 ID 无效返回无效令牌
- 成功解析后，将安全身份注入插件路由上下文

```mermaid
flowchart TD
    Req["收到插件请求"] --> Tier{"路由层级是否为 bearer？"}
    Tier -->|否| SkipBearer["跳过 Bearer 校验"]
    Tier -->|是| HasHeader{"是否存在 Authorization 头？"}
    HasHeader -->|否| Unauthorized["返回未授权"]
    HasHeader -->|是| ParseScheme["解析 Bearer 方案"]
    ParseScheme --> ValidScheme{"方案有效且令牌非空？"}
    ValidScheme -->|否| InvalidToken["返回无效令牌"]
    ValidScheme -->|是| LengthCheck{"令牌长度是否超限？"}
    LengthCheck -->|是| InvalidToken
    LengthCheck -->|否| Resolve["调用 Bearer 解析器"]
    Resolve --> Identity{"是否得到有效身份？"}
    Identity -->|否| InvalidToken
    Identity -->|是| Continue["继续路由处理"]
```

**图示来源**
- [server/internal/plugin/routes.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L120-L200)

**章节来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)

## 插件路由与请求处理

### 路由前缀与发现

所有插件路由统一挂载在 `/api/plugins/<name>/<path>`。对于 `launcher-api`，完整路径为 `/api/plugins/launcher-api/v1/...`。

插件框架在每个请求中动态查找已启用插件及其路由，因此启用或禁用插件无需重启 HTTP 服务。

### 请求处理顺序

```mermaid
flowchart TD
    Enter["进入插件处理器"] --> Split["拆分插件名与子路径"]
    Split --> Lookup["查找已启用插件实例"]
    Lookup --> Found{"插件存在且启用？"}
    Found -->|否| NotFound["返回插件未找到"]
    Found -->|是| SpecialCSRF{"是否为 _csrf？"}
    SpecialCSRF -->|是| CSRH["返回 CSRF 令牌"]
    SpecialCSRF -->|否| MatchRoute["匹配方法与路径"]
    MatchRoute --> RouteFound{"路由匹配？"}
    RouteFound -->|否| MethodOrPath["方法不允许或路径不存在"]
    RouteFound -->|是| Auth["按层级执行认证与 CSRF"]
    Auth --> RateLimit["检查限流"]
    RateLimit --> ReadBody["读取并限制请求体"]
    ReadBody --> CallPlugin["调用插件路由函数"]
    CallPlugin --> ValidateCode["校验返回状态码"]
    ValidateCode --> Marshal["序列化为 JSON 并限制大小"]
    Marshal --> Respond["写出响应与访问日志"]
```

**图示来源**
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)

### 请求体与响应限制

- 普通请求体默认限制为 64 KiB，最大允许 1 MiB
- 二进制请求体最大允许 4 MiB
- 插件响应体最大允许 1 MiB
- 响应头强制设置 `Content-Type: application/json` 与 `X-Content-Type-Options: nosniff`
- 非法状态码会被修正为 500
- 序列化失败或响应过大返回 507

这些限制防止失控插件占用过多内存或带宽。

**章节来源**
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)

## 宿主能力与插件发现

### 宿主信息快照

`HostInfo` 是插件与前端共享的安全视图，包含：

- 宿主版本
- 钩子 API 主版本
- 宿主能力列表
- 已安装插件清单
- 固定插槽顺序

它不包含插件配置、密钥或错误信息，避免泄露敏感状态。

### 前端插件 UI 注册表

前端 `web/src/pluginUI.js` 在页面加载时请求 `/api/v1/plugins/ui`，获得：

- 已安装插件列表
- 宿主能力
- 插槽列表
- 宿主版本

随后将插件国际化消息合并进站点 i18n，并提供工具函数：

| 函数 | 作用 |
|---|---|
| `hostHasCapability(cap)` | 判断宿主是否具备某能力 |
| `pages(area)` | 列出指定区域的插件页面 |
| `navPages(area)` | 列出可显示在导航中的插件页面 |
| `pageByPath(path)` | 按路径查找插件页面 |
| `slotsFor(id)` | 按插槽 ID 查找插件插槽 |
| `pluginLabel(plugin, key, fallback)` | 解析插件国际化标签 |
| `assetURL(plugin, src)` | 生成插件静态资源 URL |
| `formsFor(formID)` | 查找插件表单定义 |

```mermaid
flowchart TD
    Boot["站点前端初始化"] --> Fetch["GET /api/v1/plugins/ui"]
    Fetch --> Merge["合并插件国际化到站点语言包"]
    Merge --> Expose["暴露插件能力、插槽、页面与工具函数"]
    Expose --> Render["渲染插件页面与插槽"]
```

**图示来源**
- [web/src/pluginUI.js:1-90](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/web/src/pluginUI.js#L1-L90)

**章节来源**
- [server/internal/plugin/hostinfo.go:1-66](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/hostinfo.go#L1-L66)
- [web/src/pluginUI.js:1-90](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/web/src/pluginUI.js#L1-L90)

## 错误、限流与安全边界

### 错误格式

启动器 API 的错误体采用稳定结构：

| 字段 | 含义 |
|---|---|
| `error` | 稳定错误码 |
| `message` | 人类可读消息 |

插件框架自身也使用相同结构输出常见错误，例如插件未找到、方法不允许、路由不存在、未认证、禁止访问、CSRF 失败、请求体过大、响应过大和限流。

### 限流

当插件路由被限流时，框架返回 `429 Too Many Requests`，并设置 `Retry-After` 响应头。启动器应据此进行指数退避重试。

### 安全边界

| 风险 | 防护措施 |
|---|---|
| 失控插件无限循环 | 钩子、认证钩子、路由和加载过程均有超时 |
| 插件读取过大响应 | 响应体限制为 1 MiB |
| 插件发送超大请求 | 请求体按类型限制 |
| 插件访问任意外部地址 | 出站网络需显式权限并按白名单、路径和用户路径限制 |
| 插件读取宿主配置 | 必须声明 `config` 权限 |
| 插件访问敏感路由 | 通过路由层级和会话/Bearer 鉴权 |
| 插件篡改用户数据 | 守卫可拦截关键操作 |
| 插件泄漏密钥 | `HostInfo` 和事件载荷仅暴露安全子集 |

**章节来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)
- [server/internal/plugin/events_bridge.go:1-164](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/events_bridge.go#L1-L164)
- [server/internal/plugin/runtime_goja.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/runtime_goja.go#L1-L200)

## 性能与超时控制

### HTTP 服务器超时

`newHTTPServer` 设置了连接级超时，防止慢客户端长期占用文件描述符和 goroutine：

- 读头部超时：10 秒
- 读请求超时：120 秒
- 写响应超时：300 秒
- 空闲超时：120 秒
- 最大头部字节：1 MiB

这使皮肤站能承载较大纹理上传，同时保留慢客户端防护。

### 插件钩子与路由超时

插件运行时对以下调用施加超时：

- 钩子回调
- 认证钩子
- 插件路由
- 插件入口加载

默认加载超时为 2 秒；未配置的钩子与认证超时使用宿主默认值；路由和网络请求也可按插件声明调整。

### 资源统计

每个插件运行时维护：

- 调用总数
- 错误总数
- 超时总数
- 路由调用总数

这些指标有助于诊断哪个插件导致性能退化或频繁失败。

**章节来源**
- [server/cmd/skin-nexus/server.go:1-24](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/server.go#L1-L24)
- [server/internal/plugin/runtime_goja.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/runtime_goja.go#L1-L200)

## 故障排查

### 启动器无法访问 `/api/plugins/launcher-api/v1/meta`

**可能原因：**

- 站点未安装 `launcher-api` 插件
- 插件未启用
- 插件入口脚本加载失败
- 插件声明了路由但入口未实际注册
- 插件声明了任务但入口未注册对应处理器

**建议步骤：**

1. 确认插件已安装且启用
2. 检查插件 `plugin.json` 的 `hookApi`、`entrypoint` 和 `permissions`
3. 查看插件加载日志
4. 确认入口脚本确实调用了 `skin.route` 注册 `/v1/meta` 及业务端点

**章节来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/runtime_goja.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/runtime_goja.go#L1-L200)

### 启动器收到 `401` 或 `auth.invalid_token`

**可能原因：**

- 缺少 `Authorization` 头
- 使用了错误的认证方案
- 令牌过期
- 令牌格式不正确
- 令牌过长
- Bearer 解析器未配置

**建议步骤：**

1. 确认启动器使用的是 Yggdrasil Connect OIDC 或密码登录得到的 `access_token`
2. 检查请求头是否为 `Authorization: Bearer <token>`
3. 确认令牌未过期
4. 检查后端是否配置了 Bearer 解析器
5. 对改名或删除角色后的旧令牌执行刷新

**章节来源**
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L120-L200)

### 启动器收到 `429`

**可能原因：**

- 插件路由限流阈值过低
- 启动器重试过快

**建议步骤：**

1. 读取 `Retry-After` 响应头
2. 使用指数退避重试
3. 降低批量请求频率
4. 检查插件路由的速率限制配置

**章节来源**
- [server/internal/plugin/routes.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/plugin/routes.go#L1-L200)

### 插件页面或插槽不显示

**可能原因：**

- 插件缺少 `ui:page`、`ui:slot` 或 `ui:assets` 权限
- 页面区域与当前站点区域不匹配
- 插槽 ID 与目标插槽不一致
- 插件国际化键缺失
- 静态资源路径错误

**建议步骤：**

1. 检查 `plugin.json` 中 `permissions.ui.*` 与 `ui.pages`、`ui.slots`
2. 使用 `hostHasCapability` 判断宿主能力
3. 使用 `pages(area)` 或 `slotsFor(id)` 调试前端数据
4. 确认 `ui.assets` 指向正确目录
5. 检查资源 URL 是否包含插件版本号

**章节来源**
- [examples/plugins/hello-ui/plugin.json:1-29](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-ui/plugin.json#L1-L29)
- [examples/plugins/hello-ui/ui/hello.html:1-20](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/examples/plugins/hello-ui/ui/hello.html#L1-L20)
- [web/src/pluginUI.js:1-90](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/web/src/pluginUI.js#L1-L90)

## 结论

启动器 API 的核心设计是“规范在前、实现在后”：启动器只关心规范定义的基址、元信息探测、Bearer 认证、错误体和限流；皮肤站通过插件框架统一承担路由、鉴权、限流、日志和资源隔离。

对集成者而言，最关键的实践是：

1. 始终先探测 `/api/plugins/launcher-api/v1/meta`
2. 对所有非公开端点携带 `Authorization: Bearer`
3. 正确处理 `401`、`409`、`429` 等稳定错误
4. 在下游复刻站使用相同固定路径访问
5. 确保宿主版本满足最低要求
6. 如需自定义行为，通过插件钩子、守卫和路由扩展，而不是修改皮肤站内部实现
