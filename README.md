# 漫影精选资源库

正式目录位于 `catalog.json`，面向漫影短片管理的 GitHub 同步。每条记录保留稳定 ID、作者和原作链接。封面、成片和可编辑画布包使用 GitHub Release 附件。

当前正式目录为空。验收目录 `fixtures/catalog.json` 包含八个自制样例，每个分类一条，用于验证封面、视频、画布包和分类导入。

## 导入

在漫影管理后台打开「短片管理 → GitHub 同步」，选择分支 `main`，正式目录填 `catalog.json`。仅在测试环境使用 `fixtures/catalog.json`。保存到站点后审核发布。

## 分类键

| 分类 | 目录键 |
| --- | --- |
| 全网爆款 | `viral` |
| 精选画布 | `featured-canvas` |
| 商业广告 | `commercial` |
| 教学教程 | `tutorial` |
| 王者无界剧场计划 | `honor-of-kings` |
| 专业影视 | `film` |
| 动漫游戏 | `animation-game` |
| 教育生活 | `education-life` |

目录格式为 `lingxi-showcase-catalog` v1。附件记录包含 `releaseTag`、`assetName`、`sizeBytes` 和 `sha256`。跨分类作品以一个稳定 ID 和一个主分类入库。

[目录格式](catalog.schema.json) · [验收目录](fixtures/catalog.json)
