# 为已有仓库添加列表

只想汇总已有公开软件包时，按[列表指南](listing.md)另建仓库，在 `githubRepos` 中填写现有来源。保留原有标签、附件和发布流程。

## 保留原有 Pages 地址

1. 先保存线上索引，记录列表的 `id`、`url`、包 ID、版本、下载地址和摘要。检查现有 Pages 是否还承载其他网页。部署会替换该地址的现有网站。
2. 准备[列表工作流](https://github.com/VRCLearn/Template-VPM-Listing/blob/main/.github/workflows/build-listing.yml)及根目录的 `source.json`。保留公开 ID 和网址，按原有来源重建配置。注意生成索引的版本映射与输入配置的来源数组结构不同。
3. 将本地图片整理到 `website/`，更新引用，核对深浅主题、页头链接和翻译。准备切换时在 **Settings → Pages** 选择 **GitHub Actions**。
4. 切换前先按 [Builder 本地验证指南](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md)试构建，比较所有版本和下载目标。解决差异，避免两个工作流同时部署到同一站点。
5. 从默认分支运行 **Build VPM listing**，打开原有完整索引地址及单包索引，抽查 ZIP 摘要。保留历史发布和标签。

## 保留自定义打包

仅建列表时，已有公开 ZIP 在根目录包含包清单即可。需要复用发布流程时，在同次运行的前置作业生成[四个附件](workflows.md#发布自定义产物)，先手动验证再推送新版本标签。

从仓库根目录迁到 `Packages/<包 ID>/` 会改变 UPM 的 Git 安装地址，迁移前核对安装说明。继续使用根目录包时可显式设置 `package: .`。

---

[文档目录](README.md) · [English](../en-US/migration.md) · [日本語](../ja-JP/migration.md) · [한국어](../ko-KR/migration.md) · [繁體中文](../zh-TW/migration.md)
