# 启动器 API 集成指南

**本文引用的文件**
- [docs/launcher-api.md](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md)
- [server/internal/plugin/host.go](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/host.go)
- [server/internal/plugin/contract.go](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go)
- [server/internal/plugin/routes.go](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全特性](#性能与安全特性)
8. [故障排查](#故障排查)
9. [结论](#结论)
10. [附录：启动器登录与鉴权序列](#附录启动器登录与鉴权序列)

## 引言
本指南面向桌面“启动器”侧开发者，说明如何接入 Skin Nexus 的启动器 API。该 API 由官方插件 `launcher-api` 提供，并通过宿主插件系统暴露为固定路径 `/api/plugins/launcher-api/v1`。文档目标包括：

- 明确启动器与宿主的职责边界。
- 说明基址、公开端点、Bearer 鉴权、错误格式与限流响应。
- 解释服务端要求、权限声明和下游复刻站部署注意事项。
- 结合源码中的插件路由、鉴权中间件与运行时配置，给出可操作的集成流程。

## 项目结构
与启动器 API 直接相关的代码主要位于服务器端的插件子系统：

- `docs/launcher-api.md`：启动器 API v1 规范摘要，包含基址、鉴权方式、能力范围和服务端要求。
- `server/internal/plugin/contract.go`：插件契约、权限常量、路由层级、会话身份、钩子总线等类型定义。
- `server/internal/plugin/routes.go`：插件 HTTP 路由分发、Bearer 解析、CSRF、请求体限制、JSON 封装、访问日志等实现。
- `server/internal/plugin/host.go`：插件主机（Manager）生命周期、运行时配置、默认超时、事件与工作线程、状态持久化接口等。

```mermaid
graph TB
    A["启动器客户端"] --> B["Skin Nexus 宿主<br/>HTTP 入口"]
    B --> C["插件路由处理器<br/>routes.go"]
    C --> D["鉴权中间件<br/>Cookie / Bearer / CSRF"]
    D --> E{"路由匹配"}
    E -->|找到| F["执行 launcher-api 插件"]
    E -->|未找到| G["返回 404 / 405"]
    F --> H["账号 / 纹理 / 角色服务"]
```

图示来源
- [server/internal/plugin/routes.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L120)
- [server/internal/plugin/contract.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L1-L120)

章节来源
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/contract.go:1-235](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L1-L235)
- [server/internal/plugin/routes.go:1-462](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L462)
- [server/internal/plugin/host.go:1-250](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/host.go#L1-L250)

## 核心组件
本节从启动器视角梳理关键概念：

- **启动器 API 插件**：由 `launcher-api` 提供，注册到 `/api/plugins/launcher-api/v1`。
- **基址**：`https://<站点>/api/plugins/launcher-api/v1`。
- **公开端点**：仅 `GET <基址>/meta` 无需鉴权，用于探测站点是否安装并启用该插件。
- **鉴权方式**：其余端点使用 `Authorization: Bearer <token>`，不使用 Cookie 或 CSRF。
- **错误格式**：统一返回 `{ "error": "稳定码", "message": "人类可读信息" }`。
- **限流响应**：触发限流时返回 `429` 并附带 `Retry-After`。
- **服务端要求**：宿主版本、插件签名、权限声明、账号服务归属等。

章节来源
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md#L1-L43)

## 架构总览
启动器 API 的调用链路可以理解为三层：

1. **客户端层**：启动器负责获取 Yggdrasil OIDC 设备码流程中的 `access_token`，并按规范构造请求。
2. **宿主层**：Skin Nexus 插件主机将请求路由到已启用的插件实例，完成鉴权、限流、请求体验证与响应封装。
3. **业务层**：`launcher-api` 插件作为映射层，把启动器请求转换为账号、角色、纹理、皮肤库等服务操作；实际所有权校验、名称规则、数量上限、守卫与审计由宿主账号服务承担。

```mermaid
sequenceDiagram
    participant Launcher as "启动器"
    participant Host as "Skin Nexus 宿主"
    participant Plugin as "launcher-api 插件"
    participant Account as "账号与纹理服务"

    Launcher->>Host: GET /api/plugins/launcher-api/v1/meta
    Host-->>Launcher: 插件存在且启用 / 不存在

    Launcher->>Host: 其他端点 + Authorization: Bearer token
    Host->>Host: 解析 Bearer 令牌
    Host->>Plugin: 调用插件路由
    Plugin->>Account: 查询/创建/修改账号、角色、纹理
    Account-->>Plugin: 业务结果
    Plugin-->>Host: JSON 响应
    Host-->>Launcher: 标准错误或成功响应
```

图示来源
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:1-180](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L180)

## 详细组件分析

### 启动器 API 规范要点
`docs/launcher-api.md` 是启动器集成的权威摘要。它定义了：

- 基址与公开端点。
- 启动器登录流程：通过 Yggdrasil Connect OIDC 设备码流程获取 `access_token`，再调用 `/meta` 探测插件，后续所有请求携带 Bearer token。
- 能力范围：账号、角色、外观、纹理、皮肤库。
- 错误与限流语义。
- 服务端版本要求与权限要求。

建议启动器在首次连接时先调用 `/meta`，若返回 404，则回退到浏览器流程。

章节来源
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md#L1-L43)

### 插件契约与权限模型
`server/internal/plugin/contract.go` 定义了插件系统与宿主之间的冻结契约：

- `HookAPIVersion`：当前插件契约主版本。
- `Manifest`：插件清单，包含名称、版本、钩子 API 版本、权限、入口脚本、最小服务端版本、配置、存储、路由、UI、网络、任务、媒体、依赖与冲突声明。
- 权限常量：如 `http:routes`、`http:routes:bearer`、`account:read`、`players:read`、`players:write`、`textures:read`、`textures:write` 等。
- 路由层级：`public`、`session`、`admin`、`superadmin`、`bearer`。
- `SessionIdentity`：向插件暴露的安全子集，包含用户 ID、昵称与权限级别。
- `BearerResolver`：将 `Authorization: Bearer` 令牌解析为站点身份。
- `HookBus`：插件扩展面，允许注册过滤器、事件订阅、静态路由等。

对启动器集成而言，最重要的抽象是：

- 启动器 API 插件使用 `http:routes:bearer` 暴露 Bearer 鉴权的路由。
- 插件只负责请求与响应映射；账号所有权、角色规则、守卫与审计由宿主账号服务执行。

```mermaid
classDiagram
    class Manifest {
        +string name
        +string version
        +int hookApi
        +string[] permissions
        +string entrypoint
        +string minServer
    }

    class RouteTier {
        <<enumeration>>
        public
        session
        admin
        superadmin
        bearer
    }

    class SessionIdentity {
        +int id
        +string nickname
        +int permission
    }

    class BearerResolver {
        +ResolveBearer(ctx, token) SessionIdentity
    }

    Manifest --> RouteTier : "路由声明"
    BearerResolver --> SessionIdentity : "解析出安全身份"
```

图示来源
- [server/internal/plugin/contract.go:1-235](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L1-L235)

章节来源
- [server/internal/plugin/contract.go:1-235](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L1-L235)

### 插件路由分发与鉴权
`server/internal/plugin/routes.go` 实现了插件 HTTP 路由的核心逻辑：

- 入口路径：`/api/plugins/<name>/<path>`。
- 动态查找：每个请求从运行时的插件路由表中查找匹配项，因此启用/禁用插件不需要重启 HTTP 服务。
- Bearer 鉴权：对 `RouteTierBearer` 路由，宿主解析 `Authorization: Bearer`，失败时返回带 `WWW-Authenticate: Bearer realm="skin-nexus"` 的错误。
- 会话鉴权：对非公开且非 Bearer 的路由，宿主读取 Cookie 并解析会话。
- 管理员权限：`admin` 需要权限大于 0；`superadmin` 需要权限等于 2。
- CSRF：对非 GET/HEAD 的非 Bearer 路由，必须通过 `_csrf` 端点获取 Cookie 并在请求头中提交对应值。
- 限流：根据路由声明的速率限制返回 `429` 与 `Retry-After`。
- 请求体限制：默认文本体 64 KiB，最大 1 MiB；base64 二进制体最大 4 MiB。
- 响应限制：插件响应 JSON 序列化后最大 1 MiB。
- 访问日志：记录插件名、方法、路径、IP、状态码、耗时、路由层级与用户 ID。

```mermaid
flowchart TD
    Start(["收到 /api/plugins/<name>/<path>"]) --> Lookup["查找插件实例与路由"]
    Lookup --> Found{"路由匹配？"}
    Found -->|否| NotFound["返回 404 或 405"]
    Found -->|是| Tier{"路由层级"}
    Tier --> Public["公开路由"]
    Tier --> Bearer["Bearer 鉴权"]
    Tier --> Session["会话鉴权"]
    Public --> RateLimit["检查限流"]
    Bearer --> AuthOK{"Bearer 有效？"}
    AuthOK -->|否| BearerError["返回 401 或 503"]
    AuthOK --> Body["读取请求体"]
    Session --> AdminCheck{"管理员权限足够？"}
    AdminCheck -->|否| Forbidden["返回 403"]
    AdminCheck --> Csrf{"CSRF 验证通过？"}
    Csrf -->|否| Forbidden
    Csrf --> RateLimit
    RateLimit --> Body
    Body --> Execute["调用插件路由"]
    Execute --> Response["封装 JSON 响应"]
    Response --> Done(["返回响应"])
```

图示来源
- [server/internal/plugin/routes.go:1-220](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L220)

章节来源
- [server/internal/plugin/routes.go:1-462](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L462)

### 插件主机与运行时配置
`server/internal/plugin/host.go` 管理插件的生命周期与运行时行为：

- `RuntimeConfig`：插件主机配置，包含插件目录、宿主版本、状态存储、平台存储、审计回调、会话解析器、Cookie 名称、Bearer 解析器、账号服务、密钥盒、客户端 IP 提取、访问日志、状态目录、签名密钥环、市场地址、上传大小上限、任务队列与各类超时。
- 默认超时：Hook 超时默认 100ms，Auth 超时默认 50ms，Route 超时默认 1s，Load 超时默认 2s。
- 默认上传上限：64 MiB。
- 默认会话 Cookie 名：`skin_session`。
- `Manager`：扫描插件目录、维护插件实例、处理事件与工作线程。
- `NewHost`：创建主机并启动事件工作线程；如果配置了任务队列，还会启动两个 worker。
- `SetBearerResolver` 与 `SetAccountService`：在 HTTP 服务启动前注入 Bearer 解析器和账号服务。

对于启动器集成，最重要的点是：

- Bearer 解析由宿主提供，启动器不应信任客户端传入的用户 ID。
- 插件只负责映射；账号所有权、角色规则、守卫、事件与审计由宿主账号服务保证。

章节来源
- [server/internal/plugin/host.go:1-250](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/host.go#L1-L250)

## 依赖关系分析
启动器 API 的依赖链如下：

```mermaid
graph LR
    Launcher["启动器"] --> Routes["插件路由分发<br/>routes.go"]
    Routes --> Contract["插件契约<br/>contract.go"]
    Routes --> Host["插件主机<br/>host.go"]
    Routes --> Resolver["Bearer 解析器"]
    Routes --> Account["账号与纹理服务"]
    Contract --> Permissions["权限常量"]
    Contract --> Identity["会话身份"]
```

图示来源
- [server/internal/plugin/routes.go:1-180](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L180)
- [server/internal/plugin/contract.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L1-L200)
- [server/internal/plugin/host.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/host.go#L1-L200)

章节来源
- [server/internal/plugin/routes.go:1-462](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L462)
- [server/internal/plugin/contract.go:1-235](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L1-L235)
- [server/internal/plugin/host.go:1-250](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/host.go#L1-L250)

## 性能与安全特性
从启动器集成角度，需要注意以下宿主提供的约束：

- **请求体限制**：默认文本体 64 KiB，最大 1 MiB；base64 二进制体最大 4 MiB。启动器上传大纹理时应遵循插件规范的分块或幂等策略。
- **响应大小限制**：插件响应 JSON 序列化后最大 1 MiB，超出会返回资源不足类错误。
- **限流与重试**：路由可声明速率限制，触发时返回 `429` 并设置 `Retry-After`。启动器应实现指数退避重试。
- **鉴权错误**：Bearer 无效或缺失时可能返回 `401` 或 `503`，并附带 `WWW-Authenticate`。启动器应在 401 时刷新或重新认证。
- **CSRF 不适用于 Bearer 路由**：启动器使用 Bearer 鉴权，不依赖 Cookie 和 CSRF。
- **安全身份隔离**：`SessionIdentity` 只暴露 ID、昵称与权限；宿主不会信任客户端传入的 UID。

章节来源
- [server/internal/plugin/routes.go:1-462](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L462)
- [server/internal/plugin/contract.go:120-235](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/contract.go#L120-L235)

## 故障排查
常见问题与定位建议：

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| 启动器无法发现 `launcher-api` | 插件未安装或未启用；宿主版本过低 | 先调用 `GET /meta`；检查宿主版本与插件状态 |
| 非 `/meta` 端点返回 401 | 缺少 `Authorization: Bearer` 或 token 无效 | 确认使用 Yggdrasil `access_token`；必要时刷新 |
| 返回 503 | Bearer 解析器未配置或不可用 | 检查宿主是否正确注入 Bearer 解析器 |
| 返回 429 | 触达路由级限流 | 读取 `Retry-After` 并重试 |
| 返回 400 或体过大错误 | 请求体超过插件或宿主限制 | 检查 base64 编码大小与插件规范 |
| 返回 403 | 权限不足或守卫拒绝 | 注意账号所有权、角色规则与守卫由宿主账号服务决定 |
| 公共纹理重复上传返回 409 | 相同 `type+hash` 已存在于公共库 | 按规范复用已有纹理或使用插件定义的幂等流程 |

章节来源
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:120-462](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L120-L462)

## 结论
启动器 API 的设计将“请求映射”与“业务安全”分离：插件负责暴露稳定的 HTTP 接口，宿主负责鉴权、限流、审计、账号所有权和业务规则。对启动器开发者来说，最关键的实践是：

- 始终以 `/meta` 探测插件可用性。
- 使用 Yggdrasil OIDC 设备码流程获得的 `access_token` 作为 Bearer token。
- 正确处理 401、403、409、429 等稳定错误码。
- 尊重宿主对请求体、响应体、限流与安全的约束。
- 理解插件本身不执行业务所有权校验，相关规则由宿主账号服务保障。

## 附录：启动器登录与鉴权序列
下图总结启动器的推荐登录与鉴权流程：

```mermaid
sequenceDiagram
    participant L as "启动器"
    participant O as "Yggdrasil OIDC"
    participant S as "Skin Nexus 宿主"
    participant P as "launcher-api 插件"

    L->>O: 设备码授权流程<br/>scope 含 openid offline_access 等
    O-->>L: access_token
    L->>S: GET /api/plugins/launcher-api/v1/meta
    S-->>L: 插件可用 / 不可用
    L->>S: 其他端点 + Authorization: Bearer access_token
    S->>S: 解析 Bearer 令牌
    S->>P: 调用插件路由
    P-->>S: 业务结果
    S-->>L: JSON 响应
    Note over L,S: 401 时刷新或重新认证
```

图示来源
- [docs/launcher-api.md:1-43](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/docs/launcher-api.md#L1-L43)
- [server/internal/plugin/routes.go:1-180](https://github.com/YimingZhanshen/skin-nexus/blob/49ae40f/server/internal/plugin/routes.go#L1-L180)
