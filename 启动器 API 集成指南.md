# 启动器 API 集成指南

**本文档引用的文件**
- [launcher-api.md](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/docs/launcher-api.md)
- [routes.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go)
- [contract.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/contract.go)
- [host.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/host.go)
- [account.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/account.go)
- [runtime_account.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/runtime_account.go)
- [plugin.json](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/testdata/launcher-api/plugin.json)
- [index.js](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/testdata/launcher-api/index.js)

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 引言

启动器 API（Launcher API v1）是 Skin Nexus 平台的一项关键功能，旨在为桌面启动器提供深度集成的账号与角色管理接口。该功能由官方插件 `launcher-api` 实现，通过标准化的 RESTful API 端点，允许启动器在不依赖浏览器环境的情况下，直接执行账户内省、角色管理、外观操作及纹理库访问等任务。

本指南将深入解析 `launcher-api` 的实现机制，涵盖其基于 Bearer Token 的认证流程、宿主能力标志（Host Capabilities）的依赖关系，以及插件如何通过宿主的权限桥接（Permission Bridge）安全地访问核心业务逻辑。

## 项目结构

Skin Nexus 采用模块化设计，插件系统位于 `server/internal/plugin` 目录下。`launcher-api` 作为一个典型的“桥接型”插件，其代码逻辑分布在插件运行时（Runtime）和宿主服务（Host Service）之间。

```mermaid
graph TD
    subgraph "客户端 (Launcher)"
        Launcher["桌面启动器"]
    end

    subgraph "服务端 (Skin Nexus)"
        subgraph "插件层"
            LA_Plugin["launcher-api 插件<br/>(JS 脚本 + plugin.json)"]
        end

        subgraph "宿主核心"
            PluginMgr["插件管理器 (Manager)"]
            RouteHandler["路由处理器 (Routes)"]
            AuthBridge["认证桥接 (BearerResolver)"]
            AccountBridge["账户桥接 (AccountService)"]
        end

        subgraph "业务逻辑层"
            YggService["Yggdrasil 服务"]
            AccountSvc["账户服务"]
            Store["数据存储 (MySQL)"]
        end
    end

    Launcher -->|HTTP /api/plugins/launcher-api/v1| RouteHandler
    RouteHandler -->|鉴权| AuthBridge
    AuthBridge -->|Token 解析| YggService
    RouteHandler -->|执行 JS| LA_Plugin
    LA_Plugin -->|调用宿主 API| AccountBridge
    AccountBridge -->|执行业务| AccountSvc
    AccountSvc --> Store
```

**图表来源：**
- [routes.go:1-50](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go#L1-L50)
- [host.go:1-100](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/host.go#L1-L100)

**章节来源**
- [launcher-api.md](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/docs/launcher-api.md)
- [routes.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go)

## 核心组件

### 1. 插件契约与权限系统 (`contract.go`)

插件系统定义了一套严格的权限声明机制。`launcher-api` 需要声明以下权限才能正常运行：
- `http:routes:bearer`: 允许注册需要 Bearer Token 认证的 HTTP 路由。
- `account:read`: 读取账户基本信息。
- `players:read` / `players:write`: 读取和修改角色信息。
- `textures:read` / `textures:write`: 访问纹理库和上传外观。

这些权限在 `Manifest` 结构中声明，并在加载时由宿主进行审计。

### 2. 路由处理与认证 (`routes.go`)

宿主提供了统一的路由分发器。当请求到达 `/api/plugins/launcher-api/v1/*` 时，`Manager.Handler()` 会根据路由配置决定鉴权方式。对于 `launcher-api`，主要使用 `RouteTierBearer` 层级，通过 `resolveBearer` 方法解析 `Authorization` 头中的 Token。

### 3. 账户服务桥接 (`account.go` & `runtime_account.go`)

由于插件运行在沙箱环境中，它不能直接访问数据库。`AccountService` 接口定义了宿主向插件暴露的安全子集，包括：
- `Account()`: 获取账户摘要。
- `ListPlayers()` / `CreatePlayer()`: 角色管理。
- `UploadTexture()`: 纹理上传。

**章节来源**
- [contract.go:1-100](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/contract.go#L1-L100)
- [account.go:1-111](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/account.go#L1-L111)

## 架构概览

启动器 API 的交互遵循“探测-认证-操作”的流程。

```mermaid
sequenceDiagram
    participant L as "桌面启动器"
    participant S as "Skin Nexus Server"
    participant P as "launcher-api Plugin"
    participant H as "Host Runtime"
    participant A as "Account Service"

    L->>S: GET /api/plugins/launcher-api/v1/meta
    S-->>L: 200 OK (Plugin Metadata)

    Note over L: 获取 Access Token (OIDC/Yggdrasil)

    L->>S: GET /v1/account (Authorization: Bearer <token>)
    S->>H: resolveBearer(token)
    H->>A: Validate Token & Get Identity
    A-->>H: SessionIdentity (UID, Nickname)
    H->>P: Execute JS Handler
    P->>A: AccountService.Account(UID)
    A-->>P: AccountView
    P-->>H: Return JSON Response
    H-->>S: 200 OK
    S-->>L: Account Data
```

**图表来源：**
- [routes.go:100-150](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go#L100-L150)
- [runtime_account.go:50-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/runtime_account.go#L50-L80)

## 详细组件分析

### API 端点与认证流程

`launcher-api` 的所有受保护端点均要求 `Authorization: Bearer <token>`。宿主通过 `BearerResolver` 接口将 Token 映射为内部的 `SessionIdentity`。

#### 认证逻辑实现
在 `routes.go` 中，`resolveBearer` 负责提取并验证 Token：
1. 检查 `Authorization` 头的格式。
2. 调用配置的 `BearerResolver`（通常对接 Yggdrasil Token Ledger）。
3. 返回包含用户 ID 和权限级别的身份对象。

**章节来源**
- [routes.go:120-160](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go#L120-L160)

### 账户内省与角色管理

插件通过 `jsAccountGet` 和 `jsPlayersList` 等函数暴露数据。这些函数在 `runtime_account.go` 中实现，它们确保只有经过认证的用户才能访问自己的数据。

#### 角色创建与改名
当启动器调用创建或改名接口时，宿主会执行严格的校验逻辑（如名称唯一性、字符限制），并通过 `AccountCallMeta` 记录审计日志。

```mermaid
classDiagram
    class AccountService {
        +Account(ctx, uid) AccountView
        +ListPlayers(ctx, uid) []PlayerView
        +CreatePlayer(ctx, uid, name) PlayerView
        +RenamePlayer(ctx, uid, pid, name) PlayerView
        +UploadTexture(ctx, uid, type, png) TextureView
    }

    class AccountView {
        +int64 ID
        +string Nickname
        +int PlayerLimit
        +int PlayerCount
    }

    class PlayerView {
        +int64 ID
        +string Name
        +string UUID
        +TextureView Skin
    }

    AccountService --> AccountView : "returns"
    AccountService --> PlayerView : "returns"
```

**图表来源：**
- [account.go:10-40](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/account.go#L10-L40)
- [runtime_account.go:70-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/runtime_account.go#L70-L120)

### 纹理库与外观操作

`launcher-api` 支持从公共皮肤库导入纹理或直接上传 PNG 文件。上传过程涉及二进制数据的 Base64 编码传输，宿主在 `jsTexturesUpload` 中对其进行解码并调用底层的纹理管道。

**章节来源**
- [runtime_account.go:140-170](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/runtime_account.go#L140-L170)
- [account.go:80-111](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/account.go#L80-L111)

## 依赖分析

`launcher-api` 的成功运行依赖于宿主环境的特定版本和能力标志。

| 依赖项 | 最低版本 | 说明 |
| :--- | :--- | :--- |
| Skin Nexus Host | >= 0.4.0 | 支持 `bearer-auth.v1` 和 `binary-body.v1` |
| 插件权限 | `http:routes:bearer` | 启用机器客户端认证 |
| 账户服务 | 已配置 | 宿主必须注入 `AccountService` 实例 |

**章节来源**
- [launcher-api.md:25-35](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/docs/launcher-api.md#L25-L35)
- [host.go:40-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/host.go#L40-L60)

## 性能考量

1. **响应体限制**: 为了防止插件返回过大的数据，宿主对路由响应设置了 `maxRouteResponse` (1MB) 的上限。
2. **速率限制**: 每个路由都可以配置 `RateLimit`，宿主会根据 IP 或 UID 进行令牌桶限流。
3. **超时控制**: 插件脚本的执行受到 `RouteTimeout` (默认 1s) 的限制，防止死循环阻塞主线程。

**章节来源**
- [routes.go:20-30](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go#L20-L30)
- [host.go:50-70](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/host.go#L50-L70)

## 故障排除指南

| 错误代码 | 含义 | 解决方案 |
| :--- | :--- | :--- |
| `plugin.not_found` | 插件未安装或未启用 | 检查后台插件管理页面 |
| `auth.required` | 缺少 Bearer Token | 确保启动器已获取有效的 Access Token |
| `auth.invalid_token` | Token 无效或过期 | 重新执行 OIDC 设备码流程或刷新 Token |
| `account.unavailable` | 账户桥接未配置 | 检查服务端 `AccountService` 是否已正确注入 |

**章节来源**
- [routes.go:130-140](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/routes.go#L130-L140)
- [runtime_account.go:15-25](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/plugin/runtime_account.go#L15-L25)

## 结论

`launcher-api` 插件通过标准化的契约和安全的权限桥接，成功实现了桌面启动器与 Skin Nexus 后端的无缝集成。其基于 Bearer Token 的认证机制确保了机器客户端的安全性，而宿主提供的 `AccountService` 则保证了业务逻辑的一致性和数据的完整性。对于希望支持 Skin Nexus 生态的启动器开发者而言，遵循此 API 规范是实现深度集成的最佳实践。
