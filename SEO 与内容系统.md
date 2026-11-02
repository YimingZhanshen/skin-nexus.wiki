# SEO 与内容系统

**本文引用的文件**
- [server/internal/seo/seo.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go)
- [server/internal/announce/announce.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/announce/announce.go)
- [server/internal/store/site_options.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/site_options.go)
- [server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go)
- [server/cmd/skin-nexus/landing.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go)
- [server/cmd/skin-nexus/texturepage.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go)
- [server/internal/webi18n/webi18n.go](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go)
- [README.md](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/README.md)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能特征](#性能特征)
8. [SEO 最佳实践](#seo-最佳实践)
9. [常见问题排查](#常见问题排查)
10. [结论](#结论)

## 引言
本文聚焦 SkinNexus 的 SEO 与内容子系统，覆盖以下范围：
- SEO 引擎负责 `sitemap.xml`、`robots.txt`、`llms.txt`，以及 SPA 模板中的 meta、OG、Twitter Card、canonical、JSON-LD 注入。
- SSR 落地页 `/` 与皮肤单品页 `/skinlib/{tid}`，确保爬虫和 AI 代理可直接抓取真实内容。
- announce 公告系统：Markdown 渲染、goldmark + bluemonday 双层消毒、全局公告展示。
- i18n 中英双语支持，语言选择与站点名称、base_url、skin_domains 等 site_options 联动。
- SEO 最佳实践：预发 noindex、OG 图片、JSON-LD 结构化数据。
- 常见问题：sitemap 未更新、robots 误屏蔽、公告 XSS 过滤异常。

该项目 README 明确把“服务端渲染的 SEO 体系、皮肤详情页 URL、sitemap / robots / 逐页 meta·OG·JSON-LD”列为与同类项目的关键差异之一。

**章节来源**
- [README.md:1-109](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/README.md#L1-L109)

## 项目结构
SEO 与内容能力横跨三个层次：
- HTTP 路由层：`main.go` 注册 `/sitemap.xml`、`/robots.txt`、`/llms.txt`、`/`、`/skinlib/{tid}`。
- 页面渲染层：`landing.go`（落地页）、`texturepage.go`（皮肤详情）。
- 服务层：`seo.Engine`（SEO 配置缓存与头部注入）、`announce.Render`（公告 Markdown 消毒）、`webi18n`（中英双语）、`store`（site_options 持久化）。

```mermaid
graph TB
    Client["浏览器或搜索引擎"] --> Router["HTTP 路由<br/>server/cmd/skin-nexus/main.go"]
    Router --> Landing["落地页处理器<br/>landing.go"]
    Router --> Detail["皮肤详情处理器<br/>texturepage.go"]
    Router --> Sitemap["/sitemap.xml"]
    Router --> Robots["/robots.txt"]
    Router --> LLMSTxt["/llms.txt"]
    Landing --> SEO["SEO 引擎<br/>server/internal/seo/seo.go"]
    Detail --> SEO
    Landing --> I18n["webi18n 双语<br/>server/internal/webi18n/webi18n.go"]
    Detail --> I18n
    SEO --> Store["选项存储接口<br/>server/internal/store/site_options.go"]
    Landing --> Appearance["外观/主题注入<br/>appearance"]
    Detail --> Appearance
```

**图表来源**
- [server/cmd/skin-nexus/main.go:760-954](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L760-L954)
- [server/cmd/skin-nexus/landing.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L1-L200)
- [server/cmd/skin-nexus/texturepage.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L1-L200)
- [server/internal/seo/seo.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L1-L60)
- [server/internal/webi18n/webi18n.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L1-L60)
- [server/internal/store/site_options.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/site_options.go#L1-L40)

**章节来源**
- [server/cmd/skin-nexus/main.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L1-L60)
- [server/cmd/skin-nexus/main.go:760-954](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L760-L954)

## 核心组件
本节列出 SEO 与内容系统的核心类型与职责。

| 组件 | 位置 | 主要职责 | 关键行为 |
|---|---|---|---|
| `seo.Engine` | `server/internal/seo/seo.go` | 读取 SEO 选项、缓存、生成 robots/sitemap/LLM 文档、注入 HTML head | 60 秒内存缓存；默认启用 sitemap；按 noindex 生成 robots；为每个页面输出 JSON-LD |
| `announce.Render` | `server/internal/announce/announce.go` | 将公告 Markdown 转为安全 HTML | goldmark GFM + bluemonday UGCPolicy；失败回退为空字符串 |
| `webi18n.ResolveLang/T/F/ViewerPayload` | `server/internal/webi18n/webi18n.go` | 中英双语解析、占位符替换、脚本内 i18n 载荷 | 优先 `skin_lang` cookie，其次 Accept-Language，默认 zh-CN |
| `site_options` | `server/internal/store/site_options.go` | 站点选项读取与校验 | 兼容 blessing 原名键；name rule、upload size、announcement 等 |
| landing handler | `server/cmd/skin-nexus/landing.go` | 渲染首页 HTML | 统计、推荐皮肤、SSR 文案、SEO head 注入 |
| texture page handler | `server/cmd/skin-nexus/texturepage.go` | 渲染皮肤详情 | 公开/私有可见性控制、JSON-LD CreativeWork、noindex 私有内容 |
| 路由装配 | `server/cmd/skin-nexus/main.go` | 启动 SEO 相关 HTTP 端点 | `/sitemap.xml`、`/robots.txt`、`/llms.txt`、`/`、`/skinlib/{tid}` |

**章节来源**
- [server/internal/seo/seo.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L1-L60)
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/announce/announce.go#L1-L42)
- [server/internal/webi18n/webi18n.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L1-L60)
- [server/internal/store/site_options.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/site_options.go#L1-L40)
- [server/cmd/skin-nexus/landing.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L1-L200)
- [server/cmd/skin-nexus/texturepage.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L1-L200)
- [server/cmd/skin-nexus/main.go:760-954](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L760-L954)

## 架构总览
SEO 与内容系统的关键请求流如下：

```mermaid
sequenceDiagram
    participant Browser as "浏览器或搜索引擎"
    participant Router as "main.go 路由"
    participant Page as "landing.go 或 texturepage.go"
    participant SEO as "seo.Engine"
    participant Store as "store 选项存储"
    participant I18n as "webi18n"
    participant Theme as "appearance 主题"

    Browser->>Router: GET / 或 GET /skinlib/{tid}
    Router->>Page: 调用页面处理器
    Page->>I18n: ResolveLang(request)
    Page->>Store: 查询皮肤/用户/统计等数据
    Page->>SEO: RenderHeadWith(ctx, html, PageMeta)
    SEO->>Store: GetOption(seo_*) × N
    Store-->>SEO: 当前 SEO 设置
    SEO-->>Page: 注入 title/description/OG/canonical/JSON-LD
    Page->>Theme: Render(html)
    Theme-->>Browser: 最终 HTML
    Browser->>Router: GET /sitemap.xml
    Router->>SEO: Settings + SitemapXML
    SEO-->>Browser: XML sitemap
    Browser->>Router: GET /robots.txt
    Router->>SEO: Settings
    SEO-->>Browser: robots 文本
```

**图表来源**
- [server/cmd/skin-nexus/main.go:760-954](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L760-L954)
- [server/cmd/skin-nexus/landing.go:330-377](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L330-L377)
- [server/cmd/skin-nexus/texturepage.go:420-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L420-L528)
- [server/internal/seo/seo.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L60-L200)
- [server/internal/seo/seo.go:201-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L420)
- [server/internal/webi18n/webi18n.go:150-214](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L150-L214)

## 详细组件分析

### SEO 引擎
`seo.Engine` 是 SEO 子系统的中心。它通过 `OptionStore.GetOption/SetOption` 读写 `seo_*` 系列选项，并在内存中缓存最近一次设置，有效期约 60 秒，避免页面渲染阻塞数据库。

#### 配置项
| 选项键 | 字段 | 含义 | 默认行为 |
|---|---|---|---|
| `seo_title` | `Title` | 站点标题 | 若为空，使用站点名加固定描述后缀 |
| `seo_description` | `Description` | 站点描述 | 若为空，根据站点名生成 Minecraft 皮肤站描述 |
| `seo_keywords` | `Keywords` | keywords meta | 可选 |
| `seo_og_image` | `OGImage` | OG/Twitter 图片 | 未设置时不输出大图卡片 |
| `seo_canonical` | `Canonical` | 站点 canonical base | 默认为 BaseURL |
| `seo_sitemap` | `SitemapOn` | 是否启用 sitemap | 空值默认开启 |
| `seo_robots` | `Robots` | robots 全文 | 空值按 canonical/sitemap/noindex 自动生成 |
| `seo_noindex` | `NoIndex` | 全站 noindex | 常用于预发环境 |

#### 头部注入流程
`RenderHeadWith` 接收一个 `PageMeta`，用于页面级覆盖标题后缀、描述、canonical path、OG 图片和 JSON-LD。注入内容包括：
- `<title>`
- `<meta name="description">`
- `<meta name="keywords">`
- `<meta name="robots">`
- `<link rel="canonical">`
- `og:title`、`og:type`、`og:site_name`、`og:url`、`og:description`、`og:image`
- `twitter:card`、`twitter:title`、`twitter:description`、`twitter:image`
- 站点级 JSON-LD（WebSite + Organization）
- 页面级 JSON-LD（例如皮肤详情 CreativeWork）

```mermaid
flowchart TD
    Start(["RenderHeadWith"]) --> LoadSettings["加载 SEO 设置<br/>60 秒缓存"]
    LoadSettings --> BuildTitle["计算标题<br/>可追加页面后缀"]
    BuildTitle --> BuildDesc["计算描述<br/>可被页面元数据覆盖"]
    BuildDesc --> Canonical["构建 canonical 路径"]
    Canonical --> RobotsMeta["生成 robots meta<br/>noindex 优先"]
    RobotsMeta --> OG["写入 OG 与 Twitter 卡片"]
    OG --> SiteLD["生成站点 JSON-LD"]
    SiteLD --> PageLD["写入页面 JSON-LD"]
    PageLD --> Replace["替换模板中的 <!--skin-seo--> 标记"]
    Replace --> End(["返回完整 HTML"])
```

**图表来源**
- [server/internal/seo/seo.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L120-L200)
- [server/internal/seo/seo.go:201-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L420)

#### 静态资源与 LLM 文档
- `SitemapXML` 输出静态路由 `/` 与 `/skinlib`，并拼接调用方提供的动态条目。
- `LLMSTxt` 为 AI 答案引擎提供简洁站点地图，引用当前 canonical、描述、sitemap 地址及 Yggdrasil、Launcher API 入口。

**章节来源**
- [server/internal/seo/seo.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L1-L60)
- [server/internal/seo/seo.go:60-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L60-L200)
- [server/internal/seo/seo.go:201-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L420)

### SSR 落地页
落地页由 Go 模板直接渲染到响应体，无需 JavaScript 即可被搜索引擎阅读。它复用 SEO 注入层与外观层，因此主题 CSS、自定义头尾与 SEO 元数据一致生效。

关键数据包括：
- 语言：由 `webi18n.ResolveLang` 决定。
- 站点信息：站点名、站点 URL。
- 统计：用户数、玩家数、纹理数。
- 推荐皮肤：从公开皮肤库取前 8 条，皮肤用 body preview，披风用平铺纹理。
- 登录状态：已登录访客显示“进入用户中心”，而非注册/登录。
- 未读通知角标：与 SPA 侧栏同一来源。

落地页注入的 SEO 元数据只包含站点级描述；SPA shell 中其他非内容路径统一标记 `noindex`，避免工具页和登录墙被错误收录。

**章节来源**
- [server/cmd/skin-nexus/landing.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L1-L200)
- [server/cmd/skin-nexus/landing.go:201-377](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L201-L377)

### SSR 皮肤单品页
皮肤单品页 `/skinlib/{tid}` 是搜索引擎的核心内容页。它满足：
- 响应体中包含名称、上传者、点赞数、预览图、JSON-LD。
- 公共皮肤任何人可访问。
- 私有皮肤仅作者或管理员可见，且标记 `noindex`。
- 没有 JS 时仍可下载皮肤、查看预览。
- 有 JS 时渐进增强：静态 `<img>` 升级为 skinview3d canvas。

每个公开皮肤会输出 `CreativeWork` JSON-LD，包含：
- `name`
- `image`
- `url`
- `author`
- `genre`
- `interactionStatistic`
- 可选 `datePublished`

私有内容的 `PageMeta.NoIndex` 设为 true，使 `<meta name="robots">` 输出 `noindex, nofollow`。

```mermaid
sequenceDiagram
    participant Crawler as "搜索引擎"
    participant Handler as "texturePageHandler"
    participant Store as "store.Mysql"
    participant MD as "texturemd"
    participant SEO as "seo.Engine"

    Crawler->>Handler: GET /skinlib/{tid}
    Handler->>Store: SkinlibOne(tid, uid, admin)
    Store-->>Handler: 皮肤记录
    Handler->>MD: Render(detailMD)
    MD-->>Handler: 安全 HTML
    Handler->>SEO: RenderHeadWith(PageMeta)
    SEO-->>Handler: 注入 OG、JSON-LD、canonical、robots
    Handler-->>Crawler: text/html#59#59; charset=utf-8
```

**图表来源**
- [server/cmd/skin-nexus/texturepage.go:201-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L201-L528)
- [server/internal/seo/seo.go:201-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L420)

**章节来源**
- [server/cmd/skin-nexus/texturepage.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L1-L200)
- [server/cmd/skin-nexus/texturepage.go:201-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L201-L528)

### 公告系统与双层消毒
announce 系统负责将站点公告的 Markdown 渲染为前端可展示的 HTML。其安全模型是双层消毒：
1. **服务端**：goldmark 启用 GFM 扩展，并使用 bluemonday UGCPolicy 白名单消毒。允许链接、图片、基础格式，但剥离脚本、事件处理器、样式、iframe 等危险元素。
2. **前端**：markdown-it（`html: false`、`linkify: true`）渲染 + DOMPurify 再消毒一层后才通过 `v-html` 输出。

任何一层被绕过，另一层仍应拦截 XSS。渲染失败不会输出原始输入，而是返回空字符串，让前端隐藏公告卡片。

```mermaid
flowchart TD
    Input["公告 Markdown"] --> CheckEmpty{"是否为空？"}
    CheckEmpty -->|是| Empty["返回空字符串"]
    CheckEmpty -->|否| Goldmark["goldmark 转换为 HTML"]
    Goldmark --> Bluemonday["bluemonday UGCPolicy 消毒"]
    Bluemonday --> Output["输出安全 HTML"]
    Goldmark --> Error{"转换失败？"}
    Error -->|是| Empty
```

**图表来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/announce/announce.go#L1-L42)

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/announce/announce.go#L1-L42)

### i18n 中英双语与站点选项联动
webi18n 包维护两个服务器端语言目录：`en.json` 与 `zh-CN.json`。启动时会检查键一致性，缺失英文对应键会直接 panic，比线上出现裸 key 更早暴露问题。

语言优先级：
1. `skin_lang` Cookie（SPA 写入，SSR 可读）。
2. `Accept-Language` 请求头（按质量因子排序，前缀匹配 en/zh）。
3. 默认 `zh-CN`。

站点运行时选项在 `main.go` 中形成联动链：
- `site_name`：影响 SEO 默认标题、页脚品牌。
- `site_url`：成为 BaseURL，影响所有绝对 URL、canonical、OG image、Yggdrasil homepage。
- `skin_domains`：作为 Yggdrasil `SkinDomains` 的一部分，供启动器与客户端识别皮肤域名。
- `announcement`：公告源，服务端保持纯文本，渲染交给 announce。
- 其他如 `invite_required`、`require_verification`、`ygg_mojang_fallback`、SMTP 参数等，共同构成管理面板默认值。

```mermaid
flowchart LR
    Env["环境变量"] --> Options["options 表"]
    Options --> BaseURL["site_url → BaseURL"]
    Options --> SiteName["site_name → 站点名称"]
    Options --> SkinDomains["skin_domains → Yggdrasil 皮肤域"]
    Options --> Announcement["announcement → 公告源"]
    BaseURL --> SEO["SEO canonical / OG / JSON-LD"]
    BaseURL --> Ygg["Yggdrasil / OIDC / 绝对 URL"]
    SiteName --> Title["SEO 标题 / 页脚"]
    SkinDomains --> Clients["启动器与客户端域名白名单"]
```

**图表来源**
- [server/cmd/skin-nexus/main.go:201-300](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L201-L300)
- [server/cmd/skin-nexus/main.go:601-680](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L601-L680)
- [server/internal/webi18n/webi18n.go:150-214](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L150-L214)

**章节来源**
- [server/internal/webi18n/webi18n.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L1-L60)
- [server/internal/webi18n/webi18n.go:150-214](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L150-L214)
- [server/cmd/skin-nexus/main.go:201-300](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L201-L300)
- [server/cmd/skin-nexus/main.go:601-680](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L601-L680)

## 依赖关系分析
SEO 与内容系统的主要依赖如下：

```mermaid
classDiagram
    class Engine {
        +Settings(ctx) Settings
        +Save(ctx, settings) error
        +FillDefaults(ctx) Settings
        +RenderHead(ctx, indexHTML) string
        +RenderHeadWith(ctx, indexHTML, pm) string
        +LLMSTxt(ctx) string
        +siteJSONLD(s) string
        +SitemapXML() 为 seo 包级函数
    }

    class OptionStore {
        <<interface>>
        +GetOption(ctx, k) (string, bool, error)
        +SetOption(ctx, k, v) error
    }

    class Mysql {
        +Announcement(ctx) string
        +RegsPerIP(ctx) int
        +MaxUploadKB(ctx, hardMaxKB) int
        +ValidatePlayerName(ctx, name) error
    }

    class LandingHandler {
        +renderLanding(ctx, seoEng, appearEng, data) string
    }

    class TextureHandler {
        +texturePageHandler(st, seoEng, appearEng, ...) http.HandlerFunc
    }

    class WebI18n {
        +ResolveLang(r) string
        +T(lang, key) string
        +F(lang, key, kv...) string
        +ViewerPayload(lang) template.JS
    }

    Engine --> OptionStore : "依赖"
    Mysql ..|> OptionStore : "实现"
    LandingHandler --> Engine : "注入 SEO"
    TextureHandler --> Engine : "注入 SEO"
    LandingHandler --> WebI18n : "语言文案"
    TextureHandler --> WebI18n : "语言文案"
```

**图表来源**
- [server/internal/seo/seo.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L1-L60)
- [server/internal/seo/seo.go:201-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L420)
- [server/internal/store/site_options.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/site_options.go#L1-L40)
- [server/cmd/skin-nexus/landing.go:330-377](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L330-L377)
- [server/cmd/skin-nexus/texturepage.go:420-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L420-L528)
- [server/internal/webi18n/webi18n.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L1-L60)

**章节来源**
- [server/internal/seo/seo.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L1-L60)
- [server/internal/store/site_options.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/site_options.go#L1-L40)
- [server/cmd/skin-nexus/landing.go:330-377](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/landing.go#L330-L377)
- [server/cmd/skin-nexus/texturepage.go:420-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L420-L528)
- [server/internal/webi18n/webi18n.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L1-L60)

## 性能特征
- SEO 配置内存缓存：`Engine.Settings` 对 `seo_*` 选项做约 60 秒缓存，减少每次渲染都查库的压力。
- SPA 模板注入是纯字符串替换，不依赖 DOM 解析器，适合高并发。
- 公告渲染失败降级为空字符串，而不是传播错误。
- SSR 页面与 SPA 共享 theme-base.css 设计令牌，避免重复定义样式，提升渲染一致性。
- 皮肤详情 JSON-LD 使用 `json.Marshal` 序列化，HTML 字符转义由注入层的 `esc` 与 `ReplaceAll("</", "<\\/")` 双重保障。

这些设计使 SEO 与内容系统在普通 VPS 上也能支撑较高的页面吞吐，同时保证爬虫和 AI 代理获得稳定结构化的站点信息。

**章节来源**
- [server/internal/seo/seo.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L60-L120)
- [server/internal/seo/seo.go:380-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L380-L420)
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/announce/announce.go#L1-L42)
- [server/cmd/skin-nexus/texturepage.go:480-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L480-L528)

## SEO 最佳实践

### 预发环境使用 noindex
当站点处于预发、测试或内部部署阶段，建议启用 `seo_noindex`。此时：
- `robots.txt` 会被生成成禁止爬取全部路径。
- 页面 `<meta name="robots">` 输出 `noindex, nofollow`。
- sitemap 仍可保留，但搜索引擎通常遵循 noindex 指令。

上线前应关闭 noindex，并确保 `site_url` 指向正式域名。

**章节来源**
- [server/internal/seo/seo.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L120-L200)
- [server/internal/seo/seo.go:340-380](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L340-L380)

### OG 图片与 Twitter 卡片
- 若未设置 `seo_og_image`，OG 图片不输出，Twitter 卡片降级为摘要卡片。
- 皮肤单品页会自动使用预览图的绝对 URL 作为 OG 图片。
- 站点级 JSON-LD 会回退到 `/favicon.svg` 作为组织 logo。

建议生产环境设置明确的 OG 图片，避免社交分享只显示空白或默认图标。

**章节来源**
- [server/internal/seo/seo.go:201-340](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L340)
- [server/cmd/skin-nexus/texturepage.go:480-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L480-L528)

### JSON-LD 结构化数据
系统自动输出两类 JSON-LD：
1. **站点级**：WebSite + Organization，包含站点名、描述、搜索 action、logo。
2. **页面级**：皮肤详情 CreativeWork，包含名称、图片、作者、类型、点赞数、发布时间。

注入时对 `</` 进行转义，防止用户输入提前结束 script 标签。

**章节来源**
- [server/internal/seo/seo.go:201-340](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L201-L340)
- [server/cmd/skin-nexus/texturepage.go:480-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L480-L528)

### sitemap 与 robots 策略
- 默认启用 sitemap。
- 静态 sitemap 包含 `/` 与 `/skinlib`。
- 公开材质页由 `sitemapHandler` 自行扫描并追加：最多 5000 条 `/skinlib/{tid}`，带 `<lastmod>`（上限写死，防止大库生成爆炸）。
- robots 默认允许爬取，除非启用 noindex。
- 若手动填写 `seo_robots`，会覆盖默认生成的 robots 文本。

**章节来源**
- [server/internal/seo/seo.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L60-L120)
- [server/internal/seo/seo.go:340-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L340-L420)

## 常见问题排查

### sitemap 未更新
**可能原因：**
- sitemap 只包含静态 `/` 与 `/skinlib`，不包含全部皮肤详情。
- 动态条目需要调用方显式构造并传入 `SitemapXML`。
- `seo_sitemap` 被关闭。
- `seo_canonical` 为空时，sitemap 会使用 `BaseURL` 回退，但仍需确认外部重定向是否正确。

**排查步骤：**
1. 检查管理面板中 `seo_sitemap` 是否启用。
2. 检查调用方是否在 sitemap handler 中传入皮肤条目。
3. 检查 `site_url` 是否与反向代理一致。
4. 对比 `robots.txt` 中的 Sitemap 地址与实际返回的 `/sitemap.xml`。

**章节来源**
- [server/internal/seo/seo.go:380-420](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L380-L420)
- [server/cmd/skin-nexus/main.go:760-954](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/main.go#L760-L954)

### robots 误屏蔽
**可能原因：**
- 预发环境启用了 `seo_noindex`。
- 手动填写了 `seo_robots`，写入了 `Disallow: /`。
- 某个页面的 `PageMeta.NoIndex` 为 true（例如私有皮肤）。
- canonical 或 BaseURL 配置错误，导致搜索引擎认为站点不可达。

**排查步骤：**
1. 访问 `/robots.txt`，确认是否包含 `Disallow: /`。
2. 检查 `seo_noindex` 是否在生产环境误开。
3. 检查是否有自定义 `seo_robots`。
4. 检查具体页面 `<meta name="robots">` 是否为 `noindex, nofollow`。

**章节来源**
- [server/internal/seo/seo.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L120-L200)
- [server/internal/seo/seo.go:340-380](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/seo/seo.go#L340-L380)
- [server/cmd/skin-nexus/texturepage.go:460-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L460-L528)

### 公告 XSS 过滤异常
**可能原因：**
- 公告 Markdown 包含脚本、事件属性、iframe、style 等危险内容。
- 前端二次消毒被跳过，直接渲染原始 HTML。
- 后端渲染失败，但前端仍然尝试显示未消毒内容。

**排查步骤：**
1. 确认后端使用 `announce.Render`，而不是直接输出 Markdown。
2. 确认前端使用 marked + DOMPurify 后再通过 `v-html` 渲染。
3. 检查公告源是否为空：空公告应隐藏卡片，而不是渲染空白 HTML。
4. 若渲染失败，服务端会返回空字符串，不应回显用户输入。

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/announce/announce.go#L1-L42)
- [server/internal/store/site_options.go:10-20](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/store/site_options.go#L10-L20)

### 语言显示不正确
**可能原因：**
- `skin_lang` Cookie 过期或被手动修改为不受支持的值。
- `Accept-Language` 不符合 en/zh 前缀。
- 语言包缺少对应 key。

**排查步骤：**
1. 清除或修正 `skin_lang` Cookie。
2. 检查浏览器 `Accept-Language`。
3. 运行本地检查脚本，确认中英文 catalog 键一致。
4. 确认 SSR 页面默认回退到 zh-CN。

**章节来源**
- [server/internal/webi18n/webi18n.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L1-L60)
- [server/internal/webi18n/webi18n.go:150-214](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/internal/webi18n/webi18n.go#L150-L214)

### 皮肤详情无索引
**可能原因：**
- 该皮肤是私有内容，只有作者或管理员可见。
- 私有内容被有意标记 `noindex`。
- 搜索引擎尚未重新抓取。

**排查步骤：**
1. 以作者或管理员身份访问 `/skinlib/{tid}`，确认可渲染。
2. 检查页面 `<meta name="robots">`。
3. 确认该皮肤不是公开内容。
4. 如需收录，请将皮肤设置为公开。

**章节来源**
- [server/cmd/skin-nexus/texturepage.go:420-528](https://github.com/YimingZhanshen/skin-nexus/blob/42eff15/server/cmd/skin-nexus/texturepage.go#L420-L528)

## 结论
SkinNexus 的 SEO 与内容系统以 `seo.Engine` 为核心，围绕站点选项、SSR 页面、双语文案和双层消毒公告形成闭环。它既服务于搜索引擎与 AI 代理，也服务于真实用户：
- 首页与皮肤详情是服务端渲染的真实内容页。
- robots、sitemap、OG、JSON-LD 与站点 canonical 保持一致。
- 公告通过 goldmark + bluemonday 双层消毒降低 XSS 风险。
- i18n 与站点名称、base_url、skin_domains 等 site_options 紧密联动。
- 预发环境可通过 noindex 快速抑制索引，上线后关闭并配置 OG 图片与结构化数据。

对于运维者而言，最关键的配置是 `site_url`、`site_name`、`skin_domains`、`seo_noindex`、`seo_og_image` 和 `seo_robots`；对于开发者而言，最重要的是保持 SSR 页面与 SEO 注入层的一致性，并始终信任 announce 的双层消毒结果。
