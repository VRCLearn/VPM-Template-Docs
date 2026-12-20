# 发布第一个 Unity 软件包

以 `Alice/MyTool` 为例，完成后用户可以通过一个网站添加 VPM 列表，也可以从 GitHub Release 下载手动导入包。已有公开 ZIP 时可以直接[创建列表](listing.md)。

## 建立项目

1. 打开 [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package)，选择 **Use this template → Create a new repository**，建立公开仓库。克隆后用 Unity Hub 打开仓库根目录。示例使用 Unity 2022.3.22f1。
2. 在 Unity 选择 **Tools → VRCLearn → Package Example**，确认可以显示版本，然后关闭 Unity。
3. 将 `Packages/com.vrclearn.example` 改名为 `Packages/com.alice.mytool`，将其中 `package.json` 的 `name` 改为 `com.alice.mytool`。发布后保持这个 ID 稳定。
4. 对照[字段参考](fields.md)替换名称、简介、作者、公开邮箱、网址、版本、关键词和许可证。逐项更新或删除 `localizations`，包括 `en-US`。按需声明 `vpmDependencies`。
5. 用自己的脚本、程序集和命名空间替换示例。新项目应由 Unity 为新资源生成独立的 GUID，提交对应的 `.meta` 文件。迁入已有软件包时保留原资源 GUID。
6. 重新打开项目，检查 Console、程序集和 `Packages/packages-lock.json`。更新 README、许可证文件及 `CHANGELOG.md`，将更改提交到默认分支。

重命名软件包时，请同时替换 `Packages/.gitignore` 和 `.github/workflows/release-package.yml` 的 `package` 参数中的 `com.vrclearn.example`。前者让 Git 收录包源码，后者指定要发布的包。

省略 `package` 参数时，`Packages/` 下必须恰好有一个候选包。在 Git 仓库中，构建器会排除被忽略且未跟踪的依赖。详见[工作流参数](workflows.md)。

## 开发工程的 VPM 依赖

提交 `Packages/vpm-manifest.json`，让协作者获得开发工程的依赖和锁定版本。下载的包目录无需提交。用户安装软件包时需要的依赖，请在包内 `package.json` 的 `vpmDependencies` 中声明。

## 配置网站

修改根目录 `source.json` 中的列表身份、作者和公开索引地址，将 `githubRepos` 设为 `["Alice/MyTool"]`。参考[最小配置](listing.md)替换或删除示例图片、翻译与 `infoLink`。这三项不会根据仓库名自动更新。

在 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。只发布软件包时可以移除根目录 `source.json` 并跳过 Pages 设置。这样会停止后续建站，已部署的页面仍保留。

## 预览附件

打开 **Actions → Build and publish a VPM package → Run workflow**。手动运行只生成和验证附件。下载工作流产物，解压后检查以下四个文件。

| 文件 | 检查内容 |
| --- | --- |
| `com.alice.mytool-1.0.0.zip` | 根目录包含包清单，归档不超过 64 MiB |
| `com.alice.mytool-1.0.0.unitypackage` | 作者 Alice、显示名 My Tool 对应 `Assets/Alice/My Tool/` |
| `package.json` | 与 ZIP 内的清单逐字节一致，不超过 1 MiB |
| `SHA256SUMS.txt` | 其他三个文件的 SHA-256 摘要 |

构建器会补入包目录缺少的根目录说明、更新日志和许可文件。隐藏文件及 `node_modules` 不打包，`Samples~` 等目录只留在 ZIP 中。不要把私有文件放入包目录。同一个 Unity 工程只选一种安装方式，手动导入不会自动安装 VPM 依赖。

## 发布和验证

将包版本设为 `1.0.0`，在更新日志里写入唯一的对应条目，替换示例日期和内容。

```markdown
## [1.0.0] - 2026-12-18

### Added

- Open My Tool from the Unity Tools menu.
```

提交后在该提交上创建并推送同名稳定版本标签 `1.0.0`，不加 `v`。确认仓库允许工作流创建 Release 和触发列表工作流。检查 **Releases** 的四个附件与发布说明，再查看 **Actions → Build VPM listing**。

访问 `https://alice.github.io/MyTool/` 和 `https://alice.github.io/MyTool/index.json`。如果只有网站部署失败，修复后从默认分支重跑列表工作流，保留原发布标签。

---

[文档目录](README.md) · [English](../en-US/package.md) · [日本語](../ja-JP/package.md) · [한국어](../ko-KR/package.md) · [繁體中文](../zh-TW/package.md)
