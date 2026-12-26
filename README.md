# 捞鱼软件中心

**[下载 0.11.9](https://github.com/lyzbcy/laoyu-software-center-downloads/releases/tag/v0.11.9)**　·　[工作室官网](https://lyzbcy.top/#download/launcher)　·　[版本记录与校验表](https://github.com/lyzbcy/laoyu-software-center-downloads/releases)

Windows x64 可用安装程序或 ZIP。Mac 按芯片选择 Apple Silicon 或 Intel 的 DMG 或 ZIP。Windows 未代码签名，Mac 未经 Apple 公证。软件中心和桌宠的应用源码均为私有。

## 这版可以下载「捞鱼」了

在软件中心搜索「捞鱼」，找到毛绒桌宠，点下载。中心会按电脑选择版本、核对 SHA-256 并解压，之后就能从中心打开。桌宠 0.7.0 支持 Windows x64 和 Apple Silicon Mac，暂不支持 Intel Mac。轻量版与旧 QQ 助手分别保存资料，请保留原有知识库。

只想要桌宠，可以[直接从官网下载](https://lyzbcy.top/#download/laoyu-whale-deployer)，也可以查看[桌宠的 GitHub 发行页](https://github.com/lyzbcy/laoyu-whale-downloads/releases/tag/v0.7.0)。课程和打捞免费，造型体验不扣款。

## 集中下载统计

统一入口：<https://lyzbcy.github.io/laoyu-software-center-downloads/stats/downloads.json>

每天上海时间09:43计划采集，GitHub调度可能延迟。公开仓库使用标准Ubuntu运行器，不创建常驻服务器，也不上传Actions产物或使用缓存。注册信息在 `products.json`，只包含公开产品ID、仓库和安装包匹配规则，应用私有源码不公开。

统计所有公开Release附件（包括预发布，排除草稿）的累计 `download_count`，包含版本更新和重复下载，不代表独立用户数。没有Release来源的产品为 `null/untracked`，不写成0。单个项目采集失败保留上次计数及其真实更新时间，标记 `stale`；全部失败则保留现有公开文件。各产品计数均为GitHub附件统计，服务器、网盘和第三方镜像未计入。

`scripts/collect.py` 一次采集所有项目，同一仓库的分页列表共享；API分页增多时按实际请求计。版本展示信息共用该入口，实际下载的版本和哈希仍由客户端点击时核实。每日快照保留最近730天。

妙妙工具合集通过独立的 `statsRepo` 统计 `lyzbcy/laoyu-miaomiao-tools` 的全部 Skill ZIP 附件，统计源不等于 Windows 安装渠道。新加的统计来源放在 `additionalStats`，新客户端合并展示；`products` 的兼容条目保持旧客户端可读，避免旧版因为不认识 Skill 下载而拒绝整个数据入口。

Actions提交后显式请求Pages重建，避免内置GITHUB_TOKEN提交不触发部署而导致入口停留在旧数据。支持手动运行，API失败及推送冲突会显示失败结果。

GitHub规则依据：[Actions计费](https://docs.github.com/en/billing/concepts/product-billing/github-actions)、[REST额度](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)。GITHUB_TOKEN额度为每仓库每小时1000次请求；客户端读取Pages静态JSON不占GitHub REST API额度。

捞鱼桌宠沿用原仓库的累计下载量。旧版安装器与轻量版 ZIP 的格式不同，统计记录保留计数，省略跨版本的安装包提示。下载时由客户端按平台核对正式发行包。
