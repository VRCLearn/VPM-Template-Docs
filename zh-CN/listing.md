# 创建软件包列表

如果已有公开软件包，可用 [Template-VPM-Listing](https://github.com/VRCLearn/Template-VPM-Listing) 独立建站。新软件包与网站放在一起时使用[软件包模板](package.md)，两者读取同一套 `source.json` 配置。

## 创建仓库

选择 **Use this template → Create a new repository**。以下示例的列表仓库是 `Alice/Catalog`，已有发布的包仓库是 `Alice/MyTool`。在新仓库的 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。

## 最小配置

将根目录的 `source.json` 替换为自己的配置。列表 ID 应独立于包 ID，网址要保留仓库名的大小写。

```json
{
    "name": "Alice's Tools",
    "id": "com.alice.catalog",
    "author": { "name": "Alice" },
    "url": "https://alice.github.io/Catalog/index.json",
    "githubRepos": ["Alice/MyTool"]
}
```

上例省略了页头按钮。保留按钮时请同时修改 `infoLink.url` 和 `infoLink.text`。修改 `githubRepos` 不会更新它。检查列表翻译和图片，详见[字段参考](fields.md)。

## 选择来源

可以组合以下来源。即使列表和软件包在同一仓库，也要明确列出自己的仓库。

- **GitHub Release** 使用 `githubRepos`。默认跳过草稿，优先读取独立清单和 GitHub 提供的 ZIP 摘要。缺少独立清单时读取 ZIP，缺少摘要时下载 ZIP 计算。无效的独立清单会使构建失败。包版本取自清单。只收录指定包时使用 `{"repo":"Alice/MyTool","packages":["com.alice.mytool"]}`。
- **直接下载** 使用下方的 `packages`。每个 ZIP 的根目录清单必须与指定包名一致。将此片段合并到最小配置，删除不用的来源。

```json
{
    "packages": [
        {
            "name": "com.alice.mytool",
            "releases": ["https://downloads.example.org/MyTool-1.0.0.zip"]
        }
    ]
}
```

- **外部 VPM 索引** 使用 `vpmRepos`。例如为自己的工具收录 NDMF，保留自己的来源并加入下方的外部来源。

```json
{
    "githubRepos": ["Alice/MyTool"],
    "vpmRepos": [
        {
            "url": "https://vpm.nadena.dev/vpm.json",
            "packages": ["nadena.dev.ndmf"]
        }
    ]
}
```

构建器从不超过 16 MiB 的外部索引复制指定包的版本记录，沿用原下载地址，不重新校验上游 ZIP。仅选择可信来源。缺少指定包或同一包同一版本的清单冲突时构建失败。默认包含预发布版，按需设置 `stableOnly` 为 `true`。

在自己包的 `vpmDependencies` 声明所需版本。列表不会自动加入间接依赖。若用户没有其他来源，按需逐项收录。

## 外观

在 `source.json` 中省略 `theme` 或填写 `{}` 时，网站使用 `#6CB6FF` 和 `vibrant`。设置 `theme.color` 后，默认采用调性点缀（`tonal-spot`）生成深浅两套颜色。只填写 `theme.variant` 会导致构建失败。

```json
{
    "theme": {
        "color": "#5F8A62"
    }
}
```

可选方案有 `vibrant`、`tonal-spot`、`fidelity`、`monochrome`、`neutral`、`expressive`、`content`、`rainbow`、`fruit-salad`。

```json
{
    "bannerUrl": "website/banner.png",
    "bannerDarkUrl": "website/banner-dark.png",
    "faviconUrl": "website/favicon.png",
    "faviconDarkUrl": "website/favicon-dark.png"
}
```

图片可用相对于配置文件的路径或 HTTP(S) 网址。本地图片每个最多 8 MiB。横幅支持 AVIF、GIF、JPEG、PNG、WebP，图标支持 ICO、PNG。将图片放在 `website/`，与 Unity 的 `Assets/` 隔离。深色图必须搭配默认图，只有默认图时两种模式共用。

## 验收

提交到默认分支，检查 **Actions → Build VPM listing**。需要立即刷新时，选择默认分支手动运行。打开以下三个地址核对结果。

| 地址 | 预期 |
| --- | --- |
| `https://alice.github.io/Catalog/` | 优先展示最新稳定版，没有稳定版时展示最高预发布版 |
| `https://alice.github.io/Catalog/index.json` | 顶部按钮添加的完整列表 |
| `https://alice.github.io/Catalog/com.alice.mytool/index.json` | 仅收录指定包的独立列表 |

网站每天检查变化，内容未变时跳过部署。详见[工作流](workflows.md)和[迁移指南](migration.md)。

---

[文档目录](README.md) · [English](../en-US/listing.md) · [日本語](../ja-JP/listing.md) · [한국어](../ko-KR/listing.md) · [繁體中文](../zh-TW/listing.md)
