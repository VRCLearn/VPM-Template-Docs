# 发布第一个 Unity 软件包

以 `Alice/MyTool` 为例，完成后用户可以通过一个网站添加 VPM 列表，也可以从 GitHub Release 下载手动导入包。已有公开 ZIP 时可以直接[创建列表](listing.md)。

## 建立项目

1. 打开 [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package)，选择 **Use this template → Create a new repository**，建立公开仓库。克隆后用 Unity Hub 打开仓库根目录。模板使用 Unity 2022.3.22f1。
2. 打开 **Tools → VRCLearn → Package Maker**。以包 ID `com.alice.mytool` 和版本 `1.0.0` 为例，填写显示名称、简介、作者和公开邮箱。发布后保持包 ID 不变。

### Package Maker

Package Maker 默认跟随系统语言。你可以在窗口右上角的菜单中切换语言，下次打开时会沿用你的选择。

- **创建软件包** — 可选择 Editor、Runtime 或两者。如需独立程序集，请勾选 **生成程序集定义**。
- **转换资源** — 选择已导入的 `Assets/` 子目录。工具会连同 `.meta` 移动资源，并分离 Editor 和运行时内容。已有 `.asmdef` 或 `.asmref` 时请关闭 **生成程序集定义**。如果目录中包含 C# 脚本，请在移动后等待 Unity 重新编译完成。检查硬编码路径和程序集引用。

1. 在模板副本中勾选 **初始化仓库**，填写 `Alice/MyTool` 和主题色（如 `#6CB6FF`）。只想生成包、保留现有仓库配置时请取消勾选。
2. 在 **配色方案** 中选择 9 种方案之一，默认使用 **Tonal Spot**（调性点缀）。参见[完整方案列表](fields.md#theme-variants)。
3. **检查变更** — 核对移动和替换清单。初始化会更新 Git 忽略规则和发布目标，写入 `source.json`，重建更新日志及五语 README 和指南骨架。请先保存需要保留的内容。工具不创建备份，操作无法撤销。

    勾选初始化仓库后，请在预览中核对 `ProjectSettings/ProjectSettings.asset` 的变更。工具只更新仍为模板默认值的字段，保留自定义值。

    - 公司名取自作者，产品名取自显示名称。
    - Windows 包名取自包 ID，将 `_` 替换为 `-` 后最多取前 50 个字符。Windows 应用说明使用包简介，简介为空时使用显示名称。

4. **应用变更** — 等待 Unity 注册新包并编译通过。点击 **完成并移除 Package Maker** 后，工具会等 Unity 重新编译完成，再永久删除整个内嵌工具目录，包括本地修改。要保留工具，可在应用前取消勾选 **设置完成后移除 Package Maker**，或直接关闭结果窗口。

### 检查生成的 README

五语 README 都包含版本徽章和三个按钮。**VPM** 打开软件包网站，**UnityPackage** 打开最新发行版，**Git** 跳转到 Unity 安装说明和当前包的 Git 地址。首次公开发布后，请检查徽章和下载链接。

初始化时，工具将亮暗两套配色写入 `docs/assets/buttons/<locale>/` 下的 SVG。请将这些文件提交到 Git。移除工具后它们仍会保留。以后修改 `source.json` 的主题时，若要让按钮与网站保持一致，需单独更新 SVG。

### README 布局与图片

初始化仓库时，**README 布局**默认为**标题＋横幅**，包名显示在横幅上方。选择**仅标题**可隐藏横幅。如果图片已包含包名，可选择**仅横幅**。

初始化前可按需添加图片。共用的 84 像素图标放在 `docs/assets/icon.svg` 或 `docs/assets/icon.png`，各语言的通栏横幅放在 `docs/assets/banners/<locale>.svg` 或 `docs/assets/banners/<locale>.png`。两种格式同时存在时优先使用 SVG。操作演示图放在 `docs/assets/demos/<locale>/demo.svg`。将 `<locale>` 换成 `zh-CN` 等语言代码。缺少横幅的语言显示包名，缺少图标或演示图时省略对应图片。

英文首页是 `README.md`，其余四种语言使用 `docs/README.<locale>.md`。各首页分别链接到对应的 `docs/guide.<locale>.md` 和其中的 `#installation` 章节。翻译章节标题时请保留安装锚点。

Package Maker 在初始化时检查图片。已有仓库可以直接编辑图片链接。例如，英文首页引用 `docs/assets/banners/en-US.svg`，简体中文首页引用 `assets/banners/zh-CN.svg`。图片与引用它们的文档一起提交。保留已有的包 ID、Unity GUID、发布历史和目录来源配置。

### 手动配置已有软件包

跳过初始化时，将自己的包放入 `Packages/com.alice.mytool/`，把包清单的 `name` 设为 `com.alice.mytool`。保留原有 GUID，工具目录与自己的包分开存放。

将模板 `Packages/.gitignore` 中的包规则改为 `!/com.alice.mytool/`，再将 `.github/workflows/release-package.yml` 的 `package` 设为 `Packages/com.alice.mytool`。

省略 `package` 参数时，`Packages/` 下必须恰好有一个候选包。在 Git 仓库中，构建器会排除被忽略且未跟踪的依赖。详见[工作流参数](workflows.md)。

### 预览前检查

无论采用哪种方式，预览前都要核对[包清单字段](fields.md)、依赖、翻译、许可证和发布说明。手动导入路径为 `Assets/<author.name>/<displayName>`，请使用有效的目录名。检查 Console，提交包源码、`.meta`、更新后的锁文件和仓库改动，再推送分支进行预览。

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
