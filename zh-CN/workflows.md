# 工作流参考

两个模板都使用 [VPM-Builder-Action](https://github.com/VRCLearn/VPM-Builder-Action) 的可复用工作流。在作业级别通过 `uses` 引用。Builder 使用工作流所在仓库及对应提交检出配套代码。

## build-listing.yml

只从调用方的默认分支生成网站。先在 GitHub Pages 中选择 GitHub Actions。构建阶段只需要 `contents: read`，输出 `ready`、`artifact_name` 和 `artifact_id`。模板中的部署作业持有 `actions: read`、`pages: write`、`id-token: write`，会核验当前工作流运行内的产物名称和 ID。

| 输入 | 默认值 | 用途 |
| --- | --- | --- |
| `index-script` | 内置构建器 | 仓库内的自定义 Python 脚本，接收 `--output PATH` 和只读 GitHub 令牌。只运行可信脚本。 |
| `config-flag` | 省略 | 传入配置路径的参数，如 `--config`。 |
| `indent` | `4` | 自定义脚本生成的索引完成本地化后的 JSON 缩进。 |

根目录中的 `source.json` 控制建站。首次发布前可能跳过部署，详见[常见问题](faq.md)。模板在发布事件或默认分支的列表配置、图片及列表工作流变化后刷新。每日检查生成内容与线上 `site.sha256`，内容一致时跳过部署。手动运行会重新部署已就绪的站点。设置仓库变量 `VPM_SCHEDULED_REFRESH=false` 可关闭定时检查。

若其他发布流程使用 `GITHUB_TOKEN`，通常需要从默认分支显式触发列表构建。触发作业需要 `actions: write`。软件包模板已包含此步骤。

## release-package.yml

手动运行用于验包。新建并推送与版本匹配的稳定版标签才会发布。构建作业只读，发布需要 `contents: write`。发布后要刷新网站时再授予 `actions: write`。

| 输入 | 默认值 | 用途 |
| --- | --- | --- |
| `package` | 自动发现 | 指定包目录，例如 `Packages/com.alice.mytool`。根目录包使用 `.`，产物须输出到检出目录之外。 |
| `unity-root` | `Assets/<author.name>/<displayName>` | 手动导入位置。 |
| `root-guid` | 自动生成 | 手动导入根目录的 GUID。 |
| `refresh-listing` | `false` | 有网站配置时检查 ZIP 能否建立索引，发布成功后触发列表工作流。 |
| `artifact-name` | 省略 | 选用同次运行中其他作业上传的成品，跳过打包。不可与前面三个路径和 GUID 参数一起设置。 |

## 发布自定义产物

在同一次运行的 `build` 作业中用 `actions/upload-artifact` 上传 `release-assets/`，命名为 `custom-release`。在 `jobs` 下增加以下作业，将占位符换成已审查的完整提交号。

```yaml
    release:
        needs: build
        permissions:
            contents: write
        uses: VRCLearn/VPM-Builder-Action/.github/workflows/release-package.yml@<full-commit-sha>
        with:
            artifact-name: custom-release
```

产物根目录只放[四个发布文件](package.md)。将 `name` 和 `version` 设为清单对应值，在该目录按下列顺序生成摘要文件。

```sh
sha256sum "$name-$version.zip" "$name-$version.unitypackage" package.json > SHA256SUMS.txt
```

ZIP 根目录要包含与独立清单逐字节一致的 `package.json` 和含对应版本说明的 `CHANGELOG.md`。清单中的 `url` 为 `https://github.com/OWNER/REPO/releases/download/VERSION/NAME-VERSION.zip`。如含 `sourceRevision`，它须与当前检出的提交一致。

UnityPackage 的 gzip 文件名必须为 `archtemp.tar`，每项 GUID 记录需要 `pathname` 和 `asset.meta`。自定义构建者负责确认导入内容。发布前会重新下载附件并与验证作业的摘要核对。

## 更新策略

公开模板的网站构建默认跟随 Builder 的 `main`，软件包构建和发布固定到已审查的 40 位提交号。更换固定提交号前先审查变更并手动试运行。网站构建器更新不会改写模板仓库中的工作流文件。若长期没有仓库活动，检查 GitHub Actions 中的定时工作流是否仍启用。

---

[文档目录](README.md) · [English](../en-US/workflows.md) · [日本語](../ja-JP/workflows.md) · [한국어](../ko-KR/workflows.md) · [繁體中文](../zh-TW/workflows.md)
