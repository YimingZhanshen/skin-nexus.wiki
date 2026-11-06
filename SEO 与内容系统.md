# SEO 与内容系统

**本文引用的文件**
- [server/internal/seo/seo.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go)
- [server/internal/announce/announce.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/announce/announce.go)
- [server/cmd/skin-nexus/skinlib_ssr.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/skinlib_ssr.go)
- [server/cmd/skin-nexus/texturepage.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/texturepage.go)
- [server/cmd/skin-nexus/landing.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/landing.go)
- [server/internal/webi18n/webi18n.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/webi18n.go)
- [server/internal/webi18n/catalogs/en.json](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/catalogs/en.json)
- [server/internal/webi18n/catalogs/zh-CN.json](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/catalogs/zh-CN.json)
- [server/internal/store/site_options.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/site_options.go)
- [server/internal/config/config.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/config.go)
- [server/internal/siteurl/siteurl.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go)
- [server/cmd/skin-nexus/main.go](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [SEO 最佳实践](#seo-最佳实践)
9. [常见问题排查](#常见问题排查)
10. [结论](#结论)

## 简介
本文面向 SkinNexus 的 SEO 与内容子系统，覆盖以下职责：
- SEO 引擎负责站点元信息注入、Open Graph/Twitter 卡片、JSON-LD 结构化数据、`/sitemap.xml` 与 `/robots.txt`。
- SSR（服务端渲染）落地页与皮肤单品页，使爬虫和 AI 搜索引擎能直接读取正文。
- announce 公告系统对 Markdown 进行双层消毒后输出安全 HTML。
- i18n 中英双语支持，以及 `site_name`、`base_url`、`skin_domains` 等站点选项如何联动 SEO 与 URL 生成。
- 预发环境的 `noindex` 开关、OG 图片配置、JSON-LD 使用建议。
- sitemap 未更新、robots 误屏蔽、公告 XSS 过滤异常等问题的诊断思路。

## 项目结构
本系统主要位于 server 层的内部包与入口命令中：
- `internal/seo`：SEO 配置缓存、页面头注入、sitemap/robots/llms.txt 生成。
- `internal/announce`：Markdown → 白名单 HTML。
- `cmd/skin-nexus`：路由入口、SSR 落地页、皮肤详情页、皮肤库列表 SSR。
- `internal/webi18n`：SSR 文案与语言协商。
- `internal/store`：站点选项与公告读取。
- `internal/config`：环境变量到运行时配置的映射。
- `internal/siteurl`：统一基址与绝对路径构建器。

```mermaid
graph TB
    Main["入口 main.go<br/>解析配置、注册路由"] --> Config["config.Config<br/>BaseURL / SiteName / SkinDomains"]
    Main --> Store["store.OptionStore<br/>options 表读写"]
    Main --> SEO["seo.Engine<br/>meta/OG/JSON-LD/sitemap/robots"]
    Main --> SSR_Landing["landing.go<br/>SSR 首页"]
    Main --> SSR_Detail["texturepage.go<br/>SSR 材质详情"]
    Main --> SSR_Skinlib["skinlib_ssr.go<br/>皮肤库首屏 SSR"]
    Store --> Announce["announce.Render<br/>Markdown 消毒"]
    SEO --> WebI18n["webi18n<br/>中英文案 + 语言协商"]
    Config --> SiteURL["siteurl<br/>统一 BaseURL"]
```

**图表来源**
- [server/cmd/skin-nexus/main.go:850-902](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L850-L902)
- [server/internal/seo/seo.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L1-L120)
- [server/cmd/skin-nexus/landing.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/landing.go#L1-L60)
- [server/cmd/skin-nexus/texturepage.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/texturepage.go#L1-L60)
- [server/cmd/skin-nexus/skinlib_ssr.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/skinlib_ssr.go#L1-L40)
- [server/internal/webi18n/webi18n.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/webi18n.go#L1-L40)
- [server/internal/siteurl/siteurl.go:1-30](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go#L1-L30)

**章节来源**
- [server/internal/seo/seo.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L1-L120)
- [server/cmd/skin-nexus/main.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L1-L120)

## 核心组件
- **SEO 引擎**：从 options 表加载 `seo_*` 键，提供 60 秒内存缓存；注入 `<title>`、描述、关键词、robots、canonical、OG/Twitter 标签、JSON-LD；生成 `/sitemap.xml`、`/llms.txt`。
- **SSR 页面**：落地页 `/`、皮肤库列表 `/skinlib` 首屏、皮肤详情 `/skinlib/{tid}` 均直接返回可爬取 HTML。
- **公告渲染**：只读 `announcement` 选项，用 goldmark 渲染 GFM，再用 bluemonday UGCPolicy 白名单消毒。
- **i18n**：仅支持 `zh-CN` 与 `en`；语言优先级为 URL `?hl=`、`skin_lang` Cookie、`Accept-Language`、默认 `zh-CN`。
- **站点选项联动**：`site_name`、`site_url`/`base_url`、`skin_domains` 来自环境或 options，最终由 `siteurl.Set(BaseURL)` 成为全局绝对地址真源。

**章节来源**
- [server/internal/seo/seo.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L1-L120)
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/announce/announce.go#L1-L42)
- [server/internal/webi18n/webi18n.go:1-80](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/webi18n.go#L1-L80)
- [server/internal/store/site_options.go:1-30](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/site_options.go#L1-L30)
- [server/internal/config/config.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/config.go#L1-L120)
- [server/internal/siteurl/siteurl.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go#L1-L40)

## 架构总览
SEO 与内容系统的请求处理链路如下：

```mermaid
sequenceDiagram
    participant Crawler as "搜索引擎"
    participant Server as "main.go 路由"
    participant Handler as "SSR 处理器"
    participant SEO as "seo.Engine"
    participant Store as "store.OptionStore"
    participant I18n as "webi18n"
    participant SiteURL as "siteurl"

    Crawler->>Server: GET /skinlib/42
    Server->>Handler: texturePageHandler(...)
    Handler->>Store: 查询材质与可见性
    Handler->>SEO: RenderHeadWith(PageMeta{Lang, Title, Path, OGImage, JSONLD})
    SEO->>Store: Settings() 读取 seo_* 选项
    Store-->>SEO: Settings(缓存 60 秒)
    SEO->>SiteURL: 使用 BaseURL 构造 canonical / OG 图片
    SEO->>I18n: 根据 Lang 决定 hreflang / JSON-LD inLanguage
    Handler-->>Crawler: 完整 HTML + meta + JSON-LD
```

**图表来源**
- [server/cmd/skin-nexus/main.go:898-902](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L898-L902)
- [server/cmd/skin-nexus/texturepage.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/texturepage.go#L1-L60)
- [server/internal/seo/seo.go:201-495](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L201-L495)
- [server/internal/siteurl/siteurl.go:30-87](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go#L30-L87)
- [server/internal/webi18n/webi18n.go:120-238](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/webi18n.go#L120-L238)

## 详细组件分析

### SEO 引擎
SEO 引擎是站点对外搜索可见性的中心：
- 配置项：`seo_title`、`seo_description`、`seo_keywords`、`seo_og_image`、`seo_canonical`、`seo_sitemap`、`seo_robots`、`seo_noindex`。
- 缓存策略：`Settings()` 在 60 秒内复用上次结果；`Save()` 写入后清空缓存时间戳。
- 默认值：
  - 标题不足 15 个字符时追加“Minecraft 皮肤站”描述。
  - 未设置 canonical 时回退到 `BaseURL`。
  - robots 默认允许抓取并附带 sitemap 地址；开启 `noindex` 时改为禁止索引。
- 页面注入：`RenderHead` / `RenderHeadWith` 替换 SPA 模板中的 `<!--skin-seo-->` 标记，注入 title、description、keywords、robots、canonical、OG/Twitter、hreflang、JSON-LD。
- JSON-LD：每页注入站点级 `WebSite` + `Organization`，并在详情页可追加页面级 JSON-LD；`</` 会被转义防止提前关闭 `<script>`。
- Sitemap：静态包含 `/` 与 `/skinlib`，动态条目由调用方提供；每个 URL 同时声明 zh-CN、en、x-default 三种地址。
- LLMSTxt：面向 AI 答案引擎的简洁站点地图。

```mermaid
flowchart TD
    Start(["请求进入 SEO 引擎"]) --> Load["读取 seo_* 选项并合并默认值"]
    Load --> Cache{"60 秒缓存命中?"}
    Cache -->|是| UseCached["使用已缓存 Settings"]
    Cache -->|否| Persist["持久化 Options 表"]
    Persist --> SaveCache["保存并清空缓存时间"]
    UseCached --> BuildMeta["根据 PageMeta 构建标题/描述/路径"]
    SaveCache --> BuildMeta
    BuildMeta --> Robots["计算 robots 指令"]
    Robots --> Canonical["计算 canonical 与 hreflang"]
    Canonical --> OG["注入 OG / Twitter 标签"]
    OG --> JSONLD["注入站点级 JSON-LD"]
    JSONLD --> Inject["替换 index.html 中的 SEO 占位符"]
    Inject --> End(["返回完整 HTML"])
```

**图表来源**
- [server/internal/seo/seo.go:60-180](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L60-L180)
- [server/internal/seo/seo.go:201-495](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L201-L495)

**章节来源**
- [server/internal/seo/seo.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L1-L120)
- [server/internal/seo/seo.go:201-495](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L201-L495)

### SSR 落地页与皮肤单品页
- **落地页 `/`**：服务端直接渲染首页，展示站点介绍、统计数据、精选皮肤；语言通过 `webi18n.ResolveLang` 解析，标题、描述、SEO 由同一注入层处理。
- **皮肤库列表 `/skinlib`**：首个列表页在服务端渲染前 24 张卡片，保留排序、类型、搜索词与 `hl` 语言参数，避免爬虫拿到空壳 SPA。
- **皮肤详情 `/skinlib/{tid}`**：服务端返回名称、上传者、预览图、收藏数、来源、JSON-LD；前端再增强为 3D 预览与收藏交互。

```mermaid
classDiagram
    class LandingData {
        +string Lang
        +string SiteName
        +string SiteURL
        +int Users
        +int Players
        +int Textures
        +[]landingTexture Featured
        +bool LoggedIn
        +int Unread
    }
    class TexDetailData {
        +string Lang
        +string SiteName
        +int64 TID
        +string Name
        +string Type
        +string Model
        +string Nickname
        +int64 Likes
        +bool Public
        +string TextureURL
        +string PreviewAbsURL
        +template.HTML DetailHTML
        +string Summary
        +template.HTML FooterHTML
    }
    class SSRCard {
        +int64 TID
        +string Name
        +string Href
        +string Img
        +string Alt
        +string Who
        +string Sort
        +string Type
        +string Query
    }
    LandingData <.. TexDetailData : "共用 SSR 主题与 SEO 注入"
    SSRCard <.. TexDetailData : "都依赖 skinlib store"
```

**图表来源**
- [server/cmd/skin-nexus/landing.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/landing.go#L60-L120)
- [server/cmd/skin-nexus/texturepage.go:60-140](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/texturepage.go#L60-L140)
- [server/cmd/skin-nexus/skinlib_ssr.go:20-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/skinlib_ssr.go#L20-L60)

**章节来源**
- [server/cmd/skin-nexus/landing.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/landing.go#L1-L120)
- [server/cmd/skin-nexus/texturepage.go:1-140](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/texturepage.go#L1-L140)
- [server/cmd/skin-nexus/skinlib_ssr.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/skinlib_ssr.go#L1-L120)

### 公告系统与双层消毒
公告字段来自 `announcement` 选项，渲染流程：
1. 若内容为空，返回空字符串，前端隐藏公告卡片。
2. 使用 goldmark 渲染 GitHub Flavored Markdown，并启用 unsafe renderer，以便后续由 bluemonday 做精确白名单控制。
3. 使用 bluemonday UGCPolicy 执行白名单消毒：允许链接、图片、基础格式，移除脚本、事件处理器、样式、iframe；链接增加 `rel="nofollow noopener"`。
4. 渲染失败降级为空字符串，而不是回显未消毒输入。

```mermaid
flowchart TD
    Input["announcement Markdown"] --> Empty{"是否为空?"}
    Empty -->|是| ReturnEmpty["返回空字符串"]
    Empty -->|否| Goldmark["goldmark 渲染 GFM"]
    Goldmark --> Policy["bluemonday UGCPolicy 白名单消毒"]
    Policy --> Output["输出安全 HTML"]
    Goldmark --> Error{"渲染失败?"}
    Error -->|是| ReturnEmpty
```

**图表来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/announce/announce.go#L1-L42)
- [server/internal/store/site_options.go:12-24](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/site_options.go#L12-L24)

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/announce/announce.go#L1-L42)
- [server/internal/store/site_options.go:12-24](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/site_options.go#L12-L24)

### i18n 中英双语与站点选项联动
- **语言选择顺序**：URL `?hl=` → Cookie `skin_lang` → `Accept-Language` → 默认 `zh-CN`。
- **受支持的两种语言**：`zh-CN` 与 `en`；缺失 key 会回退到 zh-CN，仍缺失则显示 key 本身以便暴露翻译缺口。
- **文案文件**：`catalogs/zh-CN.json` 与 `catalogs/en.json`，启动时会校验英文 key 是否都有中文对应。
- **SSR 文案**：页面标题、描述、皮肤库文案、not found 文案、viewer 提示等都来自这两个 catalog。
- **站点名称与基址**：
  - `SKIN_SITE_NAME` 与 `SKIN_SERVER_NAME` 构成站点名称；setup wizard 可写 `site_name` 覆盖。
  - `SKIN_BASE_URL` 作为 `BaseURL`；最终优先级为 options 的 `site_url` → options 的 `base_url` → 环境变量。
  - `SKIN_SKIN_DOMAINS` 解析为逗号分隔的 skin 域名列表，供 Yggdrasil、Union、插件等模块使用。
  - `siteurl.Set(cfg.BaseURL)` 在所有绝对 URL 生成处生效，包括纹理地址、预览地址、页面链接。

```mermaid
flowchart TD
    Env["环境变量<br/>SKIN_BASE_URL / SKIN_SITE_NAME / SKIN_SKIN_DOMAINS"] --> Config["config.Load()"]
    Setup["Setup Wizard<br/>site_url / site_name / skin_domains"] --> Options["options 表"]
    Options --> Resolve["resolveBaseURL<br/>site_url > base_url > env"]
    Config --> Resolve
    Resolve --> SetBase["siteurl.Set(BaseURL)"]
    SetBase --> URLs["所有绝对 URL 使用统一 BaseURL"]
```

**图表来源**
- [server/internal/config/config.go:120-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/config.go#L120-L200)
- [server/cmd/skin-nexus/main.go:190-216](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L190-L216)
- [server/cmd/skin-nexus/main.go:1024-1047](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L1024-L1047)
- [server/internal/siteurl/siteurl.go:20-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go#L20-L40)

**章节来源**
- [server/internal/webi18n/webi18n.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/webi18n.go#L1-L120)
- [server/internal/webi18n/catalogs/en.json:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/catalogs/en.json#L1-L101)
- [server/internal/webi18n/catalogs/zh-CN.json:1-101](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/webi18n/catalogs/zh-CN.json#L1-L101)
- [server/internal/config/config.go:1-200](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/config/config.go#L1-L200)
- [server/cmd/skin-nexus/main.go:190-216](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L190-L216)
- [server/internal/siteurl/siteurl.go:1-87](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go#L1-L87)

## 依赖关系分析
SEO 与内容系统的组件耦合如下：

```mermaid
graph LR
    SEO["seo.Engine"] --> Store["OptionStore<br/>GetOption/SetOption"]
    SEO --> SiteDefaults["Defaults{SiteName, BaseURL}"]
    SEO --> WebI18n["webi18n.T/F/ResolveLang"]
    Landing["landing.go"] --> SEO
    TexturePage["texturepage.go"] --> SEO
    SkinlibSSR["skinlib_ssr.go"] --> SEO
    SkinlibSSR --> WebI18n
    TexturePage --> WebI18n
    Landing --> WebI18n
    Announce["announce.Render"] --> Store
    Main["main.go"] --> SEO
    Main --> Store
    Main --> WebI18n
    Main --> SiteURL["siteurl"]
```

**图表来源**
- [server/internal/seo/seo.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L1-L120)
- [server/cmd/skin-nexus/main.go:850-902](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L850-L902)
- [server/cmd/skin-nexus/landing.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/landing.go#L1-L60)
- [server/cmd/skin-nexus/texturepage.go:1-60](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/texturepage.go#L1-L60)
- [server/cmd/skin-nexus/skinlib_ssr.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/skinlib_ssr.go#L1-L40)
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/announce/announce.go#L1-L42)

**章节来源**
- [server/internal/seo/seo.go:1-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L1-L120)
- [server/cmd/skin-nexus/main.go:850-902](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L850-L902)

## 性能考量
- SEO 配置缓存：`Settings()` 最多 60 秒一次数据库查询，避免每次页面请求阻塞后端存储。
- SSR 列表分页：皮肤库列表 SSR 仅渲染 24 条，减少爬虫重复抓取时的响应体积。
- 模板函数复用：SSR 模板共享 `t` / `f` 函数，避免按语言重复解析模板。
- 文本转义：SEO 注入使用简单字符替换转义 HTML 属性与文本，避免引入 HTML 解析库开销。
- 服务器超时：HTTP 服务器设置了 ReadHeaderTimeout、ReadTimeout、WriteTimeout、IdleTimeout，缓解慢客户端与连接耗尽风险。

**章节来源**
- [server/internal/seo/seo.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L60-L120)
- [server/cmd/skin-nexus/skinlib_ssr.go:12-20](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/skinlib_ssr.go#L12-L20)
- [server/cmd/skin-nexus/server.go:1-24](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/server.go#L1-L24)

## SEO 最佳实践
- **预发环境使用 noindex**：
  - 将 `seo_noindex` 设为 true，robots 会自动变为禁止索引；页面 `<meta name="robots">` 也会写入 `noindex, nofollow`。
  - 配合 `seo_canonical` 指向预发地址，避免正式环境与预发环境互相竞争排名。
- **配置 OG 图片**：
  - 通过 `seo_og_image` 设置站点级 OG 图片；也可在单页通过 `PageMeta.OGImage` 覆盖。
  - 有 OG 图片时自动输出 `twitter:card=summary_large_image` 与 `twitter:image`。
  - JSON-LD Organization logo 默认回退到 `favicon.svg`，因此确保 favicon 存在且可访问。
- **使用 JSON-LD 结构化数据**：
  - 每页都会注入 `WebSite` 与 `Organization`，包含站点名、描述、语言、publisher、SearchAction。
  - 详情页可追加页面级 JSON-LD，例如材质实体；注入时会对 `</` 做转义，保证用户可控名称不会闭合 script 标签。
- **维护 sitemap**：
  - 确保 `seo_sitemap=true`，robots 会自动加入 `Sitemap: <canonical>/sitemap.xml`。
  - 动态皮肤页应由上游逻辑收集公开纹理 ID 并传入 `SitemapXML` 的动态条目列表。
- **规范 hreflang 与 canonical**：
  - 语言可寻址页面应设置 `PageMeta.Lang`，引擎会生成 self-canonical、alternate 与 x-default。
  - 私有内容或 owner-only 页面应设置 `NoIndex=true`，避免被收录。

**章节来源**
- [server/internal/seo/seo.go:60-180](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L60-L180)
- [server/internal/seo/seo.go:201-495](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L201-L495)

## 常见问题排查

### sitemap 未更新
可能原因：
- `seo_sitemap` 被关闭，导致 robots 不声明 sitemap 地址。
- `seo_canonical` 未设置或错误，导致 sitemap 地址不正确。
- 动态皮肤页未添加到 `SitemapXML` 的动态条目列表。
- 预发环境启用了 `seo_noindex`，但 sitemap 仍列出该页面，形成矛盾信号。

排查步骤：
1. 检查 admin 面板或 options 表中 `seo_sitemap`、`seo_canonical`。
2. 查看 `/robots.txt` 是否包含正确的 `Sitemap:` 行。
3. 查看 `/sitemap.xml` 是否包含期望的 `/skinlib` 与动态皮肤页。
4. 确认预发环境不要既 `noindex` 又上 sitemap。

**章节来源**
- [server/internal/seo/seo.go:60-120](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L60-L120)
- [server/internal/seo/seo.go:420-495](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L420-L495)

### robots 误屏蔽
可能原因：
- `seo_noindex=true` 会使 robots 全量禁止抓取。
- 自定义 `seo_robots` 覆盖了默认规则。
- 页面级 `PageMeta.NoIndex=true` 会让该页面返回 `noindex, nofollow`。

排查步骤：
1. 检查 `seo_noindex` 是否仅在预发环境开启。
2. 检查是否手动设置了 `seo_robots`。
3. 检查详情页、用户页等私有内容是否正确设置 `NoIndex`。
4. 使用搜索引擎控制台测试 robots 规则与 canonical。

**章节来源**
- [server/internal/seo/seo.go:120-180](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L120-L180)
- [server/internal/seo/seo.go:440-495](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/seo/seo.go#L440-L495)

### 公告 XSS 过滤异常
可能原因：
- 管理员直接编辑 `announcement` 选项并插入了危险内容。
- 前端未正确使用 v-html 或 DOMPurify，绕过第二层消毒。
- 第三方 Markdown 扩展引入了不被 UGCPolicy 允许的标签。

排查步骤：
1. 确认公告内容由 `announce.Render` 输出，而不是直接从 options 表插入 HTML。
2. 检查前端是否对渲染后的 HTML 再做二次消毒后再 v-html。
3. 如果业务需要特殊标签，应先审计标签安全性，再考虑定制 bluemonday policy，而不是直接关闭消毒。
4. 验证渲染失败时是否降级为空字符串，而不是回显原始输入。

**章节来源**
- [server/internal/announce/announce.go:1-42](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/announce/announce.go#L1-L42)
- [server/internal/store/site_options.go:12-24](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/store/site_options.go#L12-L24)

### 站点名称或 base_url 不正确
可能原因：
- 环境变量 `SKIN_SITE_NAME`、`SKIN_BASE_URL`、`SKIN_SKIN_DOMAINS` 与实际部署不一致。
- setup wizard 修改了 `site_name`、`site_url`、`skin_domains`，但进程尚未重启或未重新应用。
- 早期代码捕获了环境变量，而 `siteurl.Set` 是在配置完全解析后才设置。

排查步骤：
1. 确认 `site_url` 优先于 `base_url`，两者都优先于环境变量。
2. 检查 `siteurl.Get()` 是否在服务启动后可返回正确地址。
3. 检查 SEO 生成的 canonical、OG image、JSON-LD url 是否与真实访问地址一致。
4. 检查 Yggdrasil 与 Union 使用的 skin 域名是否与 `skin_domains` 一致。

**章节来源**
- [server/cmd/skin-nexus/main.go:190-216](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L190-L216)
- [server/cmd/skin-nexus/main.go:1024-1047](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/cmd/skin-nexus/main.go#L1024-L1047)
- [server/internal/siteurl/siteurl.go:1-40](https://github.com/YimingZhanshen/skin-nexus/blob/84e610d/server/internal/siteurl/siteurl.go#L1-L40)

## 结论
SkinNexus 的 SEO 与内容系统围绕三个关键点设计：
- 把 SEO 配置集中到 options 表并提供 60 秒缓存，让页面注入稳定且不阻塞数据库。
- 把爬虫最需要的内容——首页、皮肤库列表首屏、皮肤详情——做成服务端渲染，避免 SPA 空壳。
- 对公告这类用户生成内容采用 goldmark + bluemonday 的双层消毒，即使前端出错也有后端兜底。

运维时应重点关注 `seo_noindex`、`seo_canonical`、`seo_og_image`、`seo_sitemap` 与 `site_url`/`base_url` 的一致性，并确保动态皮肤页被纳入 sitemap。对于预发环境，优先启用 noindex 而非删除内容，以避免搜索引擎误判。
