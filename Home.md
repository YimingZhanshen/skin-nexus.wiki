# SkinNexus 肤枢 · 文档索引

自托管 Minecraft 皮肤站：Yggdrasil 外置登录 + OIDC 设备码免密登录 + MUA Union 联盟 + goja 插件宿主 + blessing-skin-server 无损迁移。Go 后端（`server/`）+ Vue 3 SPA（`web/`）+ MySQL 8。

本页由仓库内的 Repo Wiki 生成产物同步而来，生成基准 commit `49ae40f`。

## 目录

* [项目概览与快速上手](%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%A7%88%E4%B8%8E%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B)
  * [玩家帮助中心](%E7%8E%A9%E5%AE%B6%E5%B8%AE%E5%8A%A9%E4%B8%AD%E5%BF%83)
  * [服务器端渲染国际化](%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%AB%AF%E6%B8%B2%E6%9F%93%E5%9B%BD%E9%99%85%E5%8C%96)
* [安装与快速开始](%E5%AE%89%E8%A3%85%E4%B8%8E%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)
* [技术栈与依赖](%E6%8A%80%E6%9C%AF%E6%A0%88%E4%B8%8E%E4%BE%9D%E8%B5%96)
* [部署与运维](%E9%83%A8%E7%BD%B2%E4%B8%8E%E8%BF%90%E7%BB%B4)
  * [管理面板运维工具](%E7%AE%A1%E7%90%86%E9%9D%A2%E6%9D%BF%E8%BF%90%E7%BB%B4%E5%B7%A5%E5%85%B7)
* [构建与开发环境](%E6%9E%84%E5%BB%BA%E4%B8%8E%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83)
* [后端架构](%E5%90%8E%E7%AB%AF%E6%9E%B6%E6%9E%84)
  * [插件系统与扩展机制](%E6%8F%92%E4%BB%B6%E7%B3%BB%E7%BB%9F%E4%B8%8E%E6%89%A9%E5%B1%95%E6%9C%BA%E5%88%B6)
* [认证与账号系统](%E8%AE%A4%E8%AF%81%E4%B8%8E%E8%B4%A6%E5%8F%B7%E7%B3%BB%E7%BB%9F)
  * [站内通知系统](%E7%AB%99%E5%86%85%E9%80%9A%E7%9F%A5%E7%B3%BB%E7%BB%9F)
  * [邮箱验证流程](%E9%82%AE%E7%AE%B1%E9%AA%8C%E8%AF%81%E6%B5%81%E7%A8%8B)
* [OIDC 设备码免密登录](OIDC-%E8%AE%BE%E5%A4%87%E7%A0%81%E5%85%8D%E5%AF%86%E7%99%BB%E5%BD%95)
* [Yggdrasil 兼容层](Yggdrasil-%E5%85%BC%E5%AE%B9%E5%B1%82)
* [Union 联盟模块](Union-%E8%81%94%E7%9B%9F%E6%A8%A1%E5%9D%97)
* [纹理与皮肤库](%E7%BA%B9%E7%90%86%E4%B8%8E%E7%9A%AE%E8%82%A4%E5%BA%93)
* [数据库设计与迁移](%E6%95%B0%E6%8D%AE%E5%BA%93%E8%AE%BE%E8%AE%A1%E4%B8%8E%E8%BF%81%E7%A7%BB)
* [API 参考](API-%E5%8F%82%E8%80%83)
* [前端架构](%E5%89%8D%E7%AB%AF%E6%9E%B6%E6%9E%84)
* [主题与外观系统](%E4%B8%BB%E9%A2%98%E4%B8%8E%E5%A4%96%E8%A7%82%E7%B3%BB%E7%BB%9F)
  * [主题市场与分发](%E4%B8%BB%E9%A2%98%E5%B8%82%E5%9C%BA%E4%B8%8E%E5%88%86%E5%8F%91)
* [SEO 与内容系统](SEO-%E4%B8%8E%E5%86%85%E5%AE%B9%E7%B3%BB%E7%BB%9F)
* [安全与风控](%E5%AE%89%E5%85%A8%E4%B8%8E%E9%A3%8E%E6%8E%A7)
* [外部集成](%E5%A4%96%E9%83%A8%E9%9B%86%E6%88%90)
  * [启动器 API 集成指南](%E5%90%AF%E5%8A%A8%E5%99%A8-API-%E9%9B%86%E6%88%90%E6%8C%87%E5%8D%97)
* [测试策略](%E6%B5%8B%E8%AF%95%E7%AD%96%E7%95%A5)
* [贡献与协作](%E8%B4%A1%E7%8C%AE%E4%B8%8E%E5%8D%8F%E4%BD%9C)
* [附录](%E9%99%84%E5%BD%95)
  * [社区规范与安全政策](%E7%A4%BE%E5%8C%BA%E8%A7%84%E8%8C%83%E4%B8%8E%E5%AE%89%E5%85%A8%E6%94%BF%E7%AD%96)
