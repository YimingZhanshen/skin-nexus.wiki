# Union 联盟模块

**本文引用的文件**
- [union_boot.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go)
- [config.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go)
- [inbound.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go)
- [outbound.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go)
- [oauth2grant.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/oauth2grant.go)
- [signer.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go)
- [verify.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go)
- [union.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go)
- [union_user.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/webapi/union_user.go)
- [union.go](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go)
- [UnionView.vue](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/web/web/src/components/admin/UnionView.vue)

## 目录
1. [引言](#引言)
2. [项目结构中的联盟模块](#项目结构中的联盟模块)
3. [核心角色与职责边界](#核心角色与职责边界)
4. [架构总览](#架构总览)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性考虑](#性能与可靠性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：配置与契约清单](#附录配置与契约清单)

## 引言
Union 联盟模块用于在多个 SkinNexus 站点之间共享纹理、玩家信息与认证能力。其设计目标是“默认关闭、按需启用”，并通过热开关控制是否装配 Union Stack，避免未启用时暴露多余路由或承担额外网络开销。

本模块围绕以下概念展开：
- **Hub（枢纽）**：联盟的协调中心，负责维护成员列表、转发入站同步消息，并作为出站广播的目标之一。
- **Member（成员）**：已注册到 Hub 的站点节点，既可能接收其他成员的入站同步，也可能向 Hub 发起出站广播。
- **Inbound（入站同步）**：Hub 接收 Member 上报的同步消息后写入本地存储，并可转发给其他成员。
- **Outbound（出站广播）**：本地数据变更时，将消息广播到 Hub，由 Hub 分发给其他成员。
- **OAuth2 Grant**：跨站点的授权令牌扩展机制，允许成员站点通过 Hub 完成联合授权流程。
- **Signer / Verify（签名与验签）**：确保联盟通信的完整性与来源可信，防止伪造成员或篡改同步消息。

## 项目结构中的联盟模块
Union 相关代码分布在命令层、内部服务层、管理接口层、Web 接口层、持久化层以及前端管理界面中：

```mermaid
graph TB
    subgraph "命令与启动"
        Boot["union_boot.go<br/>热开关与 Stack 装配"]
    end

    subgraph "联盟核心"
        Config["config.go<br/>成员与开关配置"]
        Inbound["inbound.go<br/>入站同步处理"]
        Outbound["outbound.go<br/>出站广播发送"]
        OAuth["oauth2grant.go<br/>OAuth2 grant 扩展"]
        Signer["signer.go<br/>请求签名生成"]
        Verify["verify.go<br/>请求签名校验"]
    end

    subgraph "管理接口"
        AdminAPI["adminapi/union.go<br/>管理员联盟配置"]
        WebAPI["webapi/union_user.go<br/>用户侧联盟绑定接口"]
    end

    subgraph "持久化"
        Store["store/union.go<br/>成员、同步消息、密钥等存储"]
    end

    subgraph "前端"
        UI["UnionView.vue<br/>联盟状态与成员管理界面"]
    end

    Boot --> Config
    Boot --> Inbound
    Boot --> Outbound
    Boot --> OAuth
    Boot --> Signer
    Boot --> Verify

    AdminAPI --> Store
    WebAPI --> Store
    Inbound --> Store
    Outbound --> Store
    OAuth --> Store
    UI --> AdminAPI
    UI --> WebAPI
```

**图表来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/oauth2grant.go#L1-L200)
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [union_user.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/webapi/union_user.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)
- [UnionView.vue:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/web/web/src/components/admin/UnionView.vue#L1-L200)

**章节来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)

## 核心角色与职责边界

### Hub 与 Member
- **Hub**：联盟协调节点，通常只有一台或多台 Hub 实例共同维护成员拓扑；它负责接收 Member 的入站同步、维护成员列表，并向其他 Member 转发需要全局一致的数据。
- **Member**：普通站点节点，拥有自己的纹理库和玩家数据；当启用 Union 后，它会向 Hub 发起出站广播，并处理来自 Hub 的入站同步。

| 角色 | 主要职责 | 安全边界 |
|---|---|---|
| Hub | 维护成员列表、接收入站同步、分发出站广播、验证成员身份 | 必须严格校验 member_key、签名、来源地址 |
| Member | 上报本地变更、消费远程变更、参与 OAuth2 grant | 不得直接信任未验签消息，不得泄露 member_key |

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)

### Inbound 与 Outbound
- **Inbound（入站同步）**：从 Hub 或其他 Member 收到的同步消息，需先验签再落库。失败消息应记录错误并避免污染本地数据。
- **Outbound（出站广播）**：本地发生纹理上传、玩家信息变更等操作后，封装成联盟消息并发送到 Hub。发送失败时应走重试策略，但不应阻塞主业务流程。

```mermaid
flowchart TD
    Start["本地数据变更"] --> Build["封装出站消息"]
    Build --> Sign["使用 signer 生成签名"]
    Sign --> Send["通过 outbound 发送至 Hub"]
    Send --> Ok{"发送成功？"}
    Ok -->|是| Done["结束"]
    Ok -->|否| Retry["重试或降级"]
    Retry --> Done
```

**图表来源**
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)

**章节来源**
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)

### OAuth2 Grant
OAuth2 grant 扩展用于跨站点授权。典型流程是：用户在一个 Member 站点登录或授权后，Hub 协助完成跨站点令牌签发或会话映射，使其他 Member 可识别该用户的联盟身份。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Member as "Member 站点"
    participant Hub as "Hub 站点"
    participant Store as "持久化存储"

    Client->>Member: "发起跨站点授权"
    Member->>Hub: "携带签名与成员标识的请求"
    Hub->>Store: "校验成员与密钥"
    Store-->>Hub: "返回成员状态"
    Hub->>Hub: "执行 grant 逻辑"
    Hub-->>Member: "返回授权结果"
    Member->>Store: "记录授权状态"
    Member-->>Client: "返回最终令牌或回调结果"
```

**图表来源**
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/oauth2grant.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

**章节来源**
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/oauth2grant.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)

### Signer 与 Verify
- **Signer**：为出站请求生成签名，签名输入通常包含成员标识、时间戳、请求体摘要等，输出签名值。
- **Verify**：对入站请求进行签名校验，包括检查 member_key、签名算法、时间窗口、消息体一致性等。

```mermaid
classDiagram
    class Signer {
        +签名成员标识()
        +构造签名输入()
        +生成签名()
    }

    class Verify {
        +解析入站请求()
        +校验成员标识()
        +校验签名()
        +拒绝非法请求()
    }

    class Store {
        +查询成员()
        +读取成员密钥()
        +记录验签结果()
    }

    Signer --> Store : "读取成员配置"
    Verify --> Store : "校验成员与密钥"
```

**图表来源**
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

**章节来源**
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)

## 架构总览
Union 模块采用“启动期热开关 + 运行时入站出站分离”的架构：

1. 启动阶段：若 Union 未启用，则不装配 Union 路由与处理器，对外表现为 404。
2. 启用阶段：根据 config.go 加载成员列表、member_key、outbound 开关等信息，装配 inbound、outbound、oauth2grant、signer、verify。
3. 运行阶段：
   - 入站流量经 verify → inbound → store。
   - 出站流量经 signer → outbound → Hub。
   - 管理端通过 adminapi/union.go 修改成员与开关。
   - 用户端通过 webapi/union_user.go 绑定或解绑联盟身份。

```mermaid
graph LR
    Admin["管理员"] --> AdminAPI["adminapi/union.go"]
    User["用户"] --> WebAPI["webapi/union_user.go"]
    AdminAPI --> Store["store/union.go"]
    WebAPI --> Store
    Inbound["inbound.go"] --> Store
    Outbound["outbound.go"] --> Hub["Hub 站点"]
    Signer["signer.go"] --> Outbound
    Verify["verify.go"] --> Inbound
    Config["config.go"] --> Inbound
    Config --> Outbound
```

**图表来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/oauth2grant.go#L1-L200)
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [union_user.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/webapi/union_user.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

## 关键组件详解

### 热开关机制
Union 默认关闭。当未启用时：
- 联盟相关路由不注册，访问时返回 404。
- 不加载成员配置。
- 不发起出站广播。
- 不处理入站同步。

启用条件通常由配置项控制，例如 `union_outbound` 表示是否启用出站广播；同时还需要 hub 地址、member_key、签名密钥等基础配置。只有当所有必要配置合法且开关开启时，才装配 Union Stack。

```mermaid
flowchart TD
    Start["进程启动"] --> Check["检查 union_outbound 与 hub 配置"]
    Check --> Enabled{"Union 是否启用？"}
    Enabled -->|否| Skip["跳过 Union Stack 装配<br/>联盟路由返回 404"]
    Enabled -->|是| Load["加载成员列表与密钥"]
    Load --> Ready["注册入站、出站、OAuth2、签名、验签处理器"]
    Ready --> Run["正常运行联盟功能"]
```

**图表来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)

**章节来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)

### Hub 配置：member_key、outbound、inbound 验签
- **member_key**：当前站点在联盟中的唯一密钥，用于签名与验签。Hub 与 Member 必须协商一致，否则验签失败。
- **union_outbound**：控制是否主动向外广播。关闭时仍可接收入站同步，但不主动推送本地变更。
- **inbound 验签流程**：
  1. 解析入站请求的成员标识。
  2. 从存储中查找对应成员及其密钥。
  3. 校验签名算法、时间窗口、请求体摘要。
  4. 验签通过后执行业务逻辑，否则拒绝请求并记录审计日志。

```mermaid
flowchart TD
    Req["收到入站同步请求"] --> Parse["解析成员标识与签名"]
    Parse --> Lookup["查询成员与密钥"]
    Lookup --> Found{"成员存在？"}
    Found -->|否| Reject["拒绝请求"]
    Found -->|是| Verify["校验签名与时间窗口"]
    Verify --> Valid{"签名有效？"}
    Valid -->|否| Reject
    Valid -->|是| Apply["应用同步数据"]
    Apply --> Log["记录审计日志"]
    Log --> Done["返回成功响应"]
```

**图表来源**
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)

### Wire 契约冻结区
以下字段与格式属于联盟协议契约，不得随意变更：
- **成员列表字段**：成员标识、成员名称、Hub 地址、成员状态、加入时间等。
- **同步消息字段**：消息类型、源成员标识、目标成员标识、时间戳、版本号、数据负载、签名。
- **签名格式**：签名算法、签名头部、签名主体、签名值、过期时间。

任何变更都必须：
1. 向后兼容旧版本 Member。
2. 提供迁移脚本或双写兼容逻辑。
3. 更新文档与测试用例。
4. 在 Hub 与 Member 之间统一发布版本。

**章节来源**
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)

### 典型场景

#### 多站点共享纹理与玩家信息
- 每个站点维护本地纹理与玩家数据。
- 启用 Union 后，新上传纹理或更新玩家信息会通过 outbound 广播到 Hub。
- Hub 将同步消息转发给其他 Member。
- 各 Member 通过 inbound 验签后合并数据。

```mermaid
sequenceDiagram
    participant SiteA as "站点 A"
    participant Hub as "Hub"
    participant SiteB as "站点 B"
    participant Store as "存储"

    SiteA->>SiteA: "上传纹理或更新玩家信息"
    SiteA->>Hub: "出站广播"
    Hub->>Store: "记录同步消息"
    Hub->>SiteB: "转发入站同步"
    SiteB->>Store: "验签后写入本地数据"
```

**图表来源**
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

**章节来源**
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)

#### 新成员加入
- 管理员在 Hub 上添加新成员，分配 member_key。
- 新 Member 配置 hub 地址、member_key、union_outbound。
- 新 Member 启动后向 Hub 注册并拉取初始成员列表。
- Hub 验证 member_key 后接受成员。

```mermaid
sequenceDiagram
    participant Admin as "管理员"
    participant Hub as "Hub"
    participant NewMember as "新 Member"

    Admin->>Hub: "添加成员并分配 member_key"
    NewMember->>Hub: "携带 member_key 注册"
    Hub->>Hub: "验证 member_key"
    Hub-->>NewMember: "注册成功并返回成员列表"
```

**图表来源**
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)

**章节来源**
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

#### 同步失败重试
- outbound 发送失败时，应记录错误并进入重试队列。
- 重试策略包括指数退避、最大重试次数、超时控制。
- 多次失败后标记消息为失败状态，供管理员查看与人工修复。

```mermaid
flowchart TD
    Send["尝试发送出站消息"] --> Result{"发送成功？"}
    Result -->|是| End["结束"]
    Result -->|否| Count["累计失败次数"]
    Count --> Max{"超过最大重试次数？"}
    Max -->|是| Fail["标记消息失败"]
    Max -->|否| Wait["等待并指数退避"]
    Wait --> Send
```

**图表来源**
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [store/union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

**章节来源**
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)

## 依赖关系分析
Union 模块内部依赖关系如下：

```mermaid
graph TD
    Boot["union_boot.go"] --> Config["config.go"]
    Boot --> Inbound["inbound.go"]
    Boot --> Outbound["outbound.go"]
    Boot --> OAuth["oauth2grant.go"]
    Boot --> Signer["signer.go"]
    Boot --> Verify["verify.go"]

    Inbound --> Store["store/union.go"]
    Outbound --> Store
    OAuth --> Store
    AdminAPI["adminapi/union.go"] --> Store
    WebAPI["webapi/union_user.go"] --> Store
    UI["UnionView.vue"] --> AdminAPI
    UI --> WebAPI
```

**图表来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [oauth2grant.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/oauth2grant.go#L1-L200)
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [union_user.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/webapi/union_user.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)
- [UnionView.vue:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/web/web/src/components/admin/UnionView.vue#L1-L200)

**章节来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [union_user.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/webapi/union_user.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

## 性能与可靠性考虑
- **默认关闭**：未启用 Union 时零开销，避免不必要网络调用。
- **异步出站**：出站广播应尽量异步，避免阻塞主请求路径。
- **签名计算成本**：签名应在可控范围内，避免对高频请求造成过大 CPU 压力。
- **重试与熔断**：出站失败需有重试上限与熔断机制，防止雪崩。
- **入站限流**：Hub 应对入站同步做限流与去重，防止恶意成员刷屏。
- **幂等性**：同步消息应具备幂等键，避免重复写入导致数据不一致。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南

### member_key 不一致
**现象**：Member 能连接 Hub，但所有入站请求被拒绝。
**原因**：Hub 与 Member 配置的 member_key 不一致，或成员列表中成员标识与密钥不匹配。
**排查步骤**：
1. 检查 Hub 中该成员的 member_key。
2. 检查 Member 配置文件中的 member_key。
3. 确认双方成员标识一致。
4. 重新部署后观察验签日志。

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)

### 签名验签失败
**现象**：入站同步报签名无效，或出站广播无法被 Hub 接受。
**原因**：签名算法不一致、时间戳过期、请求体被篡改、member_key 错误。
**排查步骤**：
1. 检查 signer 与 verify 使用的签名算法是否一致。
2. 检查系统时间是否同步。
3. 检查请求体是否在传输过程中被代理或网关修改。
4. 核对 member_key 是否与 Hub 分配一致。

**章节来源**
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)

### 网络超时
**现象**：出站广播延迟高、重试频繁，或 Hub 不可达。
**原因**：Hub 地址配置错误、防火墙拦截、DNS 解析失败、Hub 过载。
**排查步骤**：
1. 检查 hub 地址与端口。
2. 检查网络连通性与防火墙规则。
3. 检查 Hub 健康状态与负载。
4. 调整 outbound 超时与重试参数。

**章节来源**
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)

### Hub 不可达
**现象**：Union 启用后，Member 无法正常同步，管理界面显示异常。
**原因**：Hub 宕机、网络分区、路由未装配。
**排查步骤**：
1. 确认 Union 是否真正启用。
2. 检查路由是否返回 404。
3. 检查 Hub 服务是否存活。
4. 检查 store 中成员状态。

**章节来源**
- [union_boot.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/cmd/skin-nexus/union_boot.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/adminapi/union.go#L1-L200)
- [union.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/store/union.go#L1-L200)

## 结论
Union 联盟模块以热开关为核心控制点，默认关闭、按需启用；通过 hub/member 角色划分、inbound/outbound 职责分离、OAuth2 grant 扩展以及 signer/verify 安全机制，实现多站点间纹理与玩家信息的可靠同步。运维重点在于 member_key 一致性、签名契约稳定性、网络连通性与重试策略。

[本节为总结性内容，不直接分析具体文件]

## 附录：配置与契约清单

### Union 关键配置项
| 配置项 | 含义 | 必填 | 默认行为 |
|---|---|---|---|
| hub | Hub 站点地址 | 启用时必填 | 未配置时无法出站 |
| member_key | 成员密钥 | 启用时必填 | 不一致会导致验签失败 |
| union_outbound | 是否启用出站广播 | 可选 | 默认关闭 |
| signer_algorithm | 签名算法 | 启用时建议固定 | 与 verify 保持一致 |
| inbound_timeout | 入站请求超时 | 可选 | 防止慢请求拖垮 Hub |
| outbound_retry_max | 出站最大重试次数 | 可选 | 防止无限重试 |

**章节来源**
- [config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/config.go#L1-L200)

### Wire 契约冻结字段
| 类别 | 冻结字段 | 说明 |
|---|---|---|
| 成员列表 | 成员标识、成员名称、Hub 地址、状态、加入时间 | 不得随意增删字段 |
| 同步消息 | 消息类型、源成员、目标成员、时间戳、版本、负载、签名 | 不得改变语义 |
| 签名格式 | 算法、头部、主体、签名值、过期时间 | 不得破坏兼容性 |

**章节来源**
- [inbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/inbound.go#L1-L200)
- [outbound.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/outbound.go#L1-L200)
- [signer.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/signer.go#L1-L200)
- [verify.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/0d98bc5/server/server/internal/union/verify.go#L1-L200)
