# SEO 与内容系统

**本文引用的文件**
- [server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go)
- [server/internal/seo/seo.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go)
- [server/internal/announce/announce.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go)
- [server/internal/webapi/webapi.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go)
- [server/internal/adminapi/settings.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go)
- [server/internal/store/site_options.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/store/site_options.go)
- [server/internal/i18n/i18n.go](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/i18n/i18n.go)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [SEO 最佳实践](#seo-最佳实践)
9. [常见问题排查](#常见问题排查)
10. [结论](#结论)

## 引言
本文件系统性地梳理 SkinNexus 的 SEO 与内容能力，包括：
- SEO 引擎：`sitemap.xml`、`robots.txt`、SPA 头部的 `title` / `description` / `keywords` / `canonical` / `og:*` / JSON-LD 注入。
- SSR 落地页与皮肤单品页：根路径返回带统计数据的落地页，`/skinlib/{tid}` 是搜索引擎可抓取的服务器端渲染页面。
- 公告系统：Markdown 源文本、双层消毒（服务端 goldmark + bluemonday）、前端再次消毒后展示。
- i18n 中英双语与站点配置联动：站点名称、`site_url`/`base_url`、`skin_domains` 等通过设置面板和启动期解析驱动站点行为。
- SEO 最佳实践：预发环境使用 `noindex`、正确配置 OG 图片、JSON-LD 结构化数据。
- 常见问题：sitemap 未更新、robots 误屏蔽、公告 XSS 过滤异常。

## 项目结构
与 SEO 和内容相关的主要代码分布在以下模块：
- `server/cmd/skin-nexus/main.go`：HTTP 路由入口，装配 SEO 引擎、主题注册表、SPA 处理器、健康检查、`/sitemap.xml` 与 `/robots.txt`。
- `server/internal/seo/seo.go`：SEO 引擎实现，负责读取站点选项、缓存配置、注入头部元信息、生成 sitemap。
- `server/internal/announce/announce.go`：公告 Markdown 渲染与白名单消毒。
- `server/internal/webapi/webapi.go`：公开 API，包括公告读取、站点能力配置。
- `server/internal/adminapi/settings.go`：管理面板设置项白名单与校验。
- `server/internal/store/site_options.go`：站点选项读取、角色名规则、上传大小等存储侧工具。
- `server/internal/i18n/i18n.go`：API 错误消息键空间，为后端国际化预留命名空间。

```mermaid
graph TB
    Main["main.go<br/>HTTP 入口与路由"] --> SEODir["seo.go<br/>SEO 引擎"]
    Main --> WebAPI["webapi.go<br/>公开 API"]
    Main --> Store["store/site_options.go<br/>站点选项"]
    WebAPI --> Announce["announce.go<br/>公告渲染"]
    SEODir --> Store
    Admin["adminapi/settings.go<br/>设置面板"] --> Store
```

**图表来源**
- [server/cmd/skin-nexus/main.go:580-620](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L580-L620)
- [server/internal/seo/seo.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L1-L40)
- [server/internal/webapi/webapi.go:130-150](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L130-L150)
- [server/internal/announce/announce.go:1-20](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go#L1-L20)
- [server/internal/adminapi/settings.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L1-L40)
- [server/internal/store/site_options.go:1-20](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/store/site_options.go#L1-L20)

**章节来源**
- [server/cmd/skin-nexus/main.go:1-50](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L1-L50)
- [server/internal/seo/seo.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L1-L40)

## 核心组件
### SEO 引擎
SEO 引擎从 options 表中读取 `seo_*` 配置，并维护一个 60 秒内存缓存。默认值由 `SiteName` 和 `BaseURL` 填充；当未显式配置时，会回退到站点名称、规范 URL、以及根据 `SitemapOn` 与 `NoIndex` 生成的 robots 策略。

关键职责：
- 读取与保存 SEO 设置。
- 注入 SPA `index.html` 中的 `<title>`、meta 描述、关键词、robots、canonical、OG 标题/类型/URL/描述/图片、JSON-LD。
- 生成符合 Sitemap 0.9 规范的 XML。
- 对注入内容进行 HTML 属性转义，避免 XSS。

**章节来源**
- [server/internal/seo/seo.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L1-L40)
- [server/internal/seo/seo.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L41-L120)
- [server/internal/seo/seo.go:201-284](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L201-L284)

### 公告系统
公告系统采用“双层消毒”设计：
- 服务端层：goldmark 将 Markdown 转为 HTML，bluemonday 使用 UGC 白名单策略清洗脚本、事件处理器、样式、iframe 等危险内容，并为链接添加 `rel="nofollow noopener"`。
- 前端层：前端拿到原始 Markdown 与服务端已消毒 HTML，再经 marked 与 DOMPurify 处理后才渲染。

这种设计保证即使某一层被绕过，另一层仍可拦截 XSS；渲染失败或空输入会降级为空字符串，不会回显未消毒内容。

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go#L1-L42)
- [server/internal/webapi/webapi.go:746-758](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L746-L758)

### 公开 API 与站点能力
- `/api/v1/announcement`：返回原始 Markdown 与服务端消毒后的 HTML。前端用原始值做二次消毒，空公告隐藏卡片。
- `/api/v1/site-config`：返回前端是否显示邀请码字段、邮件功能是否可用等无认证能力标志。

**章节来源**
- [server/internal/webapi/webapi.go:137-150](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L137-L150)
- [server/internal/webapi/webapi.go:253-268](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L253-L268)
- [server/internal/webapi/webapi.go:746-758](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L746-L758)

### 站点名称、base_url、skin_domains 联动
启动期会从数据库选项与环境变量中解析站点运行参数：
- `site_name`：用于页面标题、邮件主题、登录态文案等。
- `site_url`：优先于旧键 `base_url`，两者都无效时才回退到环境变量。值必须是 `http://` 或 `https://` 绝对地址，末尾斜杠会被修剪。
- `skin_domains`：逗号分隔的皮肤域名列表，影响 Yggdrasil metadata 的皮肤来源。

设置面板中这些键受白名单保护，且部分键标注“重启后生效”，因为路由、签名器、OIDC issuer、纹理 URL 等是在进程启动时构建的。

**章节来源**
- [server/cmd/skin-nexus/main.go:95-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L95-L120)
- [server/cmd/skin-nexus/main.go:700-730](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L700-L730)
- [server/internal/adminapi/settings.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L1-L80)

### i18n 中英双语支持
当前 `i18n` 包主要用于 API 错误响应键命名空间，例如 `common.bad_body`、`setup.already_done`、`theme.not_found` 等。后端先返回稳定的机器可读 `code`，前端再通过语言包翻译并回退到 `message`。这为后续中英双语扩展提供了统一前缀与重构安全点。

**章节来源**
- [server/internal/i18n/i18n.go:1-32](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/i18n/i18n.go#L1-L32)

## 架构总览
下面的图展示了请求如何进入 HTTP 入口、经过 SEO 注入、公告渲染与站点配置暴露。

```mermaid
sequenceDiagram
    participant Crawler as "搜索引擎"
    participant Client as "浏览器客户端"
    participant Main as "main.go 路由"
    participant SEODir as "seo.go"
    participant WebAPI as "webapi.go"
    participant Announce as "announce.go"
    participant Store as "store/site_options.go"

    Crawler->>Main: GET /sitemap.xml
    Main->>SEODir: Settings()
    SEODir->>Store: GetOption(seo_*)
    Store-->>SEODir: 配置
    SEODir-->>Main: Settings
    Main-->>Crawler: application/xml sitemap

    Client->>Main: GET /
    Main->>SEODir: RenderHeadWith(indexHTML, pageMeta)
    SEODir->>Store: GetOption(seo_*)
    Store-->>SEODir: 配置
    SEODir-->>Client: text/html 带 SEO 注入

    Client->>WebAPI: GET /api/v1/announcement
    WebAPI->>Store: Announcement()
    Store-->>WebAPI: Markdown 源
    WebAPI->>Announce: Render(markdown)
    Announce-->>WebAPI: 消毒 HTML
    WebAPI-->>Client: {announcement, html}
```

**图表来源**
- [server/cmd/skin-nexus/main.go:580-620](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L580-L620)
- [server/internal/seo/seo.go:121-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L121-L200)
- [server/internal/webapi/webapi.go:746-758](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L746-L758)
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go#L1-L42)
- [server/internal/store/site_options.go:17-28](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/store/site_options.go#L17-L28)

## 详细组件分析

### SEO 引擎内部流程
SEO 引擎的核心数据结构包括 `Settings`、`Defaults`、`Engine` 与每页覆盖 `PageMeta`。`Settings` 缓存一次 60 秒；每次读取时批量拉取 `seo_title`、`seo_description`、`seo_keywords`、`seo_og_image`、`seo_canonical`、`seo_sitemap`、`seo_robots`、`seo_noindex`。保存时会清空缓存时间戳，使下次读取重新加载。

`RenderHeadWith` 负责把站点级与页面级元信息合并成一段 head 片段，替换模板中的占位标记。所有用户可控值都会经过 HTML 转义；JSON-LD 会通过替换 `</` 来防止提前关闭 script 标签。

```mermaid
flowchart TD
    Start(["调用 RenderHeadWith"]) --> Load["读取 SEO Settings(带 60s 缓存)"]
    Load --> ApplyMeta{"是否存在页面级 PageMeta"}
    ApplyMeta -->|是| Merge["合并 title 后缀、描述、canonical、OG 图片、JSON-LD"]
    ApplyMeta -->|否| UseDefault["使用站点级 title/description/canonical"]
    Merge --> Robots["计算 meta robots 与 robots.txt 策略"]
    UseDefault --> Robots
    Robots --> Inject["转义并拼接 <title>、meta、canonical、og:*、JSON-LD"]
    Inject --> Replace["替换 index.html 中的 SEO 占位符"]
    Replace --> End(["返回完整 HTML"])
```

**图表来源**
- [server/internal/seo/seo.go:121-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L121-L200)
- [server/internal/seo/seo.go:201-284](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L201-L284)

**章节来源**
- [server/internal/seo/seo.go:41-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L41-L120)
- [server/internal/seo/seo.go:121-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L121-L200)
- [server/internal/seo/seo.go:201-284](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L201-L284)

### sitemap.xml 生成流程
`sitemapHandler` 会先检查 `seo_sitemap` 开关；如果关闭则返回 404。开启后，静态收录首页 `/` 与公开皮肤库列表 `/skinlib`，再从存储查询最多 5000 个公开纹理 ID，转换为 `/skinlib/{tid}` 条目。最终调用 `SitemapXML` 生成标准 XML。

```mermaid
flowchart TD
    Request["GET /sitemap.xml"] --> CheckSwitch["检查 seo_sitemap 是否启用"]
    CheckSwitch -->|关闭| NotFound["返回 404"]
    CheckSwitch -->|启用| FetchPublic["查询公开纹理 ID(上限 5000)"]
    FetchPublic --> BuildEntries["构造 /skinlib/{tid} 条目"]
    BuildEntries --> CallBuilder["调用 SitemapXML(canonical, baseURL, entries)"]
    CallBuilder --> Return["返回 application/xml"]
```

**图表来源**
- [server/cmd/skin-nexus/main.go:822-850](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L822-L850)
- [server/internal/seo/seo.go:240-284](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L240-L284)

**章节来源**
- [server/cmd/skin-nexus/main.go:822-850](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L822-L850)
- [server/internal/seo/seo.go:240-284](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L240-L284)

### robots.txt 策略
robots 内容由 `defaultRobots` 决定：
- 若 `NoIndex` 为真，则禁止所有爬取。
- 否则允许爬取，并在 `SitemapOn` 为真且 canonical 非空时追加 `Sitemap:` 行。
- 页面级 `RenderHeadWith` 还会在 HTML 的 `meta robots` 中写入 `noindex, nofollow` 或 `index, follow`，与全局开关配合。

**章节来源**
- [server/internal/seo/seo.go:150-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L150-L200)
- [server/cmd/skin-nexus/main.go:850-860](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L850-L860)

### SSR 落地页与皮肤单品页
根路径 `/` 由 SPA 处理器返回服务器端渲染的落地页，包含站点名称、用户数、玩家数、材质数与精选公开皮肤卡片。该路径优先于普通 SPA catch-all，因此首次访问者与爬虫能看到真实内容而非空壳。

皮肤单品页 `/skinlib/{tid}` 是公开的服务器端渲染内容页，适合搜索引擎抓取；私有纹理只对所有者渲染，并通过 `PageMeta.NoIndex` 控制不被索引。

```mermaid
graph TB
    Root["/"] --> Landing["renderLanding<br/>站点名称+统计+精选皮肤"]
    SkinlibTid["/skinlib/{tid}"] --> TexturePage["texturePageHandler<br/>SSR 皮肤详情"]
    OtherSPA["其他 SPA 路径"] --> Shell["index.html<br/>SEO + 主题注入"]
```

**图表来源**
- [server/cmd/skin-nexus/main.go:580-620](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L580-L620)
- [server/cmd/skin-nexus/main.go:730-820](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L730-L820)

**章节来源**
- [server/cmd/skin-nexus/main.go:580-620](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L580-L620)
- [server/cmd/skin-nexus/main.go:730-820](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L730-L820)

### 公告渲染与双层消毒
公告读取流程如下：
1. 管理面板接受 Markdown 源文本，长度上限 4096。
2. 公开 API 返回原始 Markdown 与服务端消毒 HTML。
3. 服务端使用 goldmark 渲染 Markdown，再用 bluemonday UGC 策略清理危险节点。
4. 前端拿到原始 Markdown 后再次消毒，然后渲染到视图。

```mermaid
flowchart TD
    Admin["管理面板写入 announcement"] --> Store["options 表"]
    Store --> API["GET /api/v1/announcement"]
    API --> Raw["返回 raw Markdown"]
    API --> Sanitize["announce.Render(raw)"]
    Sanitize --> Goldmark["goldmark 渲染 Markdown"]
    Goldmark --> Policy["bluemonday 白名单消毒"]
    Policy --> Frontend["前端 marked + DOMPurify 再消毒"]
```

**图表来源**
- [server/internal/webapi/webapi.go:746-758](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L746-L758)
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go#L1-L42)
- [server/internal/adminapi/settings.go:20-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L20-L60)

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go#L1-L42)
- [server/internal/webapi/webapi.go:746-758](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L746-L758)
- [server/internal/adminapi/settings.go:20-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L20-L60)

### 站点名称、base_url、skin_domains 启动期解析
启动期解析优先级如下：
- `site_name`：若环境变量未设置，则读取 options 表中的 `site_name`。
- `server_name`：同上。
- `site_url`：优先于旧键 `base_url`，两者都无效才回退到环境变量；仅接受 `http://` 或 `https://`。
- `skin_domains`：若环境变量未设置，则读取 options 表中逗号分隔的值并拆分。

这些值随后被传入 SEO 引擎、皮肤纹理服务、OIDC issuer 构建逻辑与设置面板默认值。

**章节来源**
- [server/cmd/skin-nexus/main.go:95-120](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L95-L120)
- [server/cmd/skin-nexus/main.go:700-730](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L700-L730)
- [server/internal/adminapi/settings.go:20-40](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L20-L40)

## 依赖关系分析
SEO 与内容系统的依赖关系如下：

```mermaid
graph LR
    Main["main.go"] --> SEO["seo.go"]
    Main --> WebAPI["webapi.go"]
    Main --> Store["store/site_options.go"]
    WebAPI --> Announce["announce.go"]
    SEO --> Store
    Admin["adminapi/settings.go"] --> Store
```

- `main.go` 依赖 `seo.Engine`、`store.Mysql`、`webapi.Backend`、`announce` 间接通过 webapi 使用。
- `seo.go` 依赖 store 的 `GetOption` / `SetOption` 接口，不直接耦合具体数据库实现。
- `webapi.go` 通过 store 读取公告与站点能力，并通过 announce 包消毒公告。
- `adminapi/settings.go` 提供设置项白名单，限制可写 key、数值范围、布尔值、正则、PEM 密钥等。
- `store/site_options.go` 提供公告、注册 IP 上限、上传大小、角色名规则等选项消费方法。

**图表来源**
- [server/cmd/skin-nexus/main.go:580-620](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L580-L620)
- [server/internal/seo/seo.go:41-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L41-L80)
- [server/internal/webapi/webapi.go:130-150](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L130-L150)
- [server/internal/adminapi/settings.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L1-L80)
- [server/internal/store/site_options.go:17-28](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/store/site_options.go#L17-L28)

**章节来源**
- [server/cmd/skin-nexus/main.go:580-620](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L580-L620)
- [server/internal/seo/seo.go:41-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L41-L80)
- [server/internal/webapi/webapi.go:130-150](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L130-L150)
- [server/internal/adminapi/settings.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L1-L80)
- [server/internal/store/site_options.go:17-28](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/store/site_options.go#L17-L28)

## 性能考虑
- SEO 设置缓存：`Settings()` 对选项进行 60 秒内存缓存，避免每次页面请求都查库。
- Sitemap 条目上限：公开纹理详情页最多收录 5000 条，防止 sitemap 膨胀。
- 公告渲染：空输入直接返回空字符串；渲染失败降级为空，而不是回显未消毒内容。
- SPA 注入路径：只有非 API 路径且非真实静态资源时才读取 `index.html` 注入 SEO 与主题，减少不必要的磁盘 IO。
- 设置面板输入校验：数值、布尔值、正则、PEM、site_url 格式都在请求阶段校验，避免脏数据污染运行时配置。

[本节为通用性能建议，不直接分析具体代码段]

## SEO 最佳实践

### 预发环境使用 noindex
在测试、预发或敏感部署环境中，应开启 `seo_noindex`。此时：
- HTML 的 `meta robots` 写入 `noindex, nofollow`。
- `robots.txt` 默认策略变为禁止所有路径。
- 不建议同时开启 sitemap，除非你明确希望搜索引擎收录测试站点。

**章节来源**
- [server/internal/seo/seo.go:150-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L150-L200)
- [server/cmd/skin-nexus/main.go:850-860](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L850-L860)

### 正确配置 OG 图片
OG 图片分为站点级与页面级：
- 站点级：通过 `seo_og_image` 设置。
- 页面级：通过 `PageMeta.OGImage` 覆盖，适用于皮肤单品页等需要不同分享图的场景。
- 所有 OG 值都会经过 HTML 转义，避免属性注入。

**章节来源**
- [server/internal/seo/seo.go:121-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L121-L200)
- [server/internal/seo/seo.go:201-240](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L201-L240)

### 使用 JSON-LD 结构化数据
JSON-LD 通过 `PageMeta.JSONLD` 注入，适合皮肤详情、站点信息、面包屑等结构化数据。实现中对 `</` 做了特殊替换，确保无法提前关闭 script 标签；但上层仍应只注入合法 JSON，不要拼接不可信用户输入。

**章节来源**
- [server/internal/seo/seo.go:121-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L121-L200)
- [server/internal/seo/seo.go:201-240](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L201-L240)

### 规范 URL 与站点地址
- `site_url` 或 `base_url` 必须为 http(s) 绝对地址。
- 它们会作为 canonical 基址、sitemap base、纹理 URL 与 OIDC issuer 的基础。
- 设置面板要求以 http(s) 开头并去掉末尾斜杠；启动期再次校验非法值，避免直写数据库污染运行时。

**章节来源**
- [server/cmd/skin-nexus/main.go:700-730](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L700-L730)
- [server/internal/adminapi/settings.go:180-220](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L180-L220)

### 谨慎配置 robots 与 sitemap
- 若不需要搜索引擎收录，开启 `noindex` 即可让 robots 默认禁止爬取。
- 若只需要公开皮肤库和单品页被收录，保持 `seo_sitemap` 开启，并确保 canonical 与 `site_url` 一致。
- 不要手动在 robots 中写死与站点地址不一致的 Sitemap 行，以免搜索引擎抓取到错误 URL。

**章节来源**
- [server/internal/seo/seo.go:150-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L150-L200)
- [server/cmd/skin-nexus/main.go:822-850](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L822-L850)

## 常见问题排查

### sitemap 未更新
可能原因：
- `seo_sitemap` 被关闭，导致 `/sitemap.xml` 返回 404。
- `site_url` 或 `base_url` 未正确设置，导致 canonical 与 sitemap base 不符合预期。
- 公开纹理数量超过 5000 上限，超出的条目不会进入 sitemap。
- 新增皮肤不是公开皮肤，因此不会被收录。

排查步骤：
1. 检查管理面板中 `seo_sitemap` 是否为真。
2. 访问 `/sitemap.xml`，确认返回的是 application/xml 且包含 `/skinlib/{tid}`。
3. 核对 `site_url` 与 `base_url`，确保是 http(s) 绝对地址。
4. 确认目标纹理是公开皮肤，且上传时间有效。

**章节来源**
- [server/cmd/skin-nexus/main.go:822-850](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L822-L850)
- [server/internal/seo/seo.go:240-284](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L240-L284)
- [server/cmd/skin-nexus/main.go:700-730](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L700-L730)

### robots 误屏蔽
可能原因：
- 开启了 `seo_noindex`，导致 robots 默认禁止所有路径。
- 自定义 `seo_robots` 覆盖了默认策略。
- 页面级 `PageMeta.NoIndex` 被用于私有内容，导致某些页面不被索引。

排查步骤：
1. 访问 `/robots.txt`，查看当前策略。
2. 检查 `seo_noindex` 是否在预发环境误开。
3. 检查是否设置了自定义 robots 内容。
4. 确认私有页面是否需要 `noindex`。

**章节来源**
- [server/internal/seo/seo.go:150-200](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/seo/seo.go#L150-L200)
- [server/cmd/skin-nexus/main.go:850-860](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/cmd/skin-nexus/main.go#L850-L860)

### 公告 XSS 过滤异常
可能原因：
- 管理员直接写入了脚本、事件处理器、iframe 或样式。
- 前端没有执行二次消毒就直接 v-html。
- Markdown 源过长或被截断，导致渲染异常。

排查步骤：
1. 检查公告长度是否超过 4096。
2. 使用管理面板编辑公告，避免直接操作数据库。
3. 检查前端是否正确调用了 `/api/v1/announcement` 并使用返回的 `html` 字段。
4. 确认前端在渲染前使用了 marked 与 DOMPurify 进行二次消毒。

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/announce/announce.go#L1-L42)
- [server/internal/webapi/webapi.go:746-758](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/webapi/webapi.go#L746-L758)
- [server/internal/adminapi/settings.go:20-60](https://github.com/YimingZhanshen/skin-nexus/blob/642c82f/server/internal/adminapi/settings.go#L20-L60)

## 结论
SkinNexus 的 SEO 与内容系统围绕三个关键点展开：
- SEO 引擎以 options 为中心，兼顾缓存、默认值、页面级覆盖与安全转义，提供 sitemap、robots、OG 与 JSON-LD。
- 公告系统采用双层消毒，既保留 Markdown 表达能力，又降低 XSS 风险。
- 站点名称、`site_url`/`base_url`、`skin_domains` 通过设置面板与启动期解析联动，直接影响页面标题、规范 URL、纹理来源与 SEO 输出。

运维时应特别注意预发环境的 `noindex`、OG 图片与 JSON-LD 的结构化数据完整性，并在修改站点地址后验证 sitemap 与 robots 的行为是否符合预期。

[本节为总结性内容，不直接分析具体代码段]
