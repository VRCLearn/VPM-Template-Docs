# 软件包和列表字段参考

以下必填项以 VRCLearn 模板和内置工作流为准。使用其他发布工具时，字段要求可能不同。首次套用模板时，建议在两个 JSON 文件中搜索 `vrclearn`，忽略大小写，逐项检查作者、翻译和链接。

## package.json

默认位置为 `Packages/<包 ID>/package.json`。这里的字段描述一个版本的软件包。[发布指南](package.md)中的最小示例如下。

```json
{
    "name": "com.alice.mytool",
    "version": "1.0.0",
    "displayName": "My Tool",
    "author": {
        "name": "Alice",
        "email": "alice@example.org"
    }
}
```

### 发布必填项

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `name` | 字符串 | 稳定的包 ID。至少两段，以点分隔。每段以小写字母或数字开头，后续可包含连字符和下划线。用于依赖声明和附件命名。 |
| `version` | 字符串 | 稳定版 `X.Y.Z`，多位数字不以零开头。须与新标签及更新日志一致。 |
| `displayName` | 字符串 | 默认显示名，兼作手动导入的末级目录。 |
| `author` | 对象 | 包作者，包含以下两个必填字段。 |
| `author.name` | 字符串 | 作者名，兼作手动导入的上级目录。 |
| `author.email` | 必填字符串 | 包作者的联系邮箱，随软件包清单公开。 |

通过 Unity 手动导入 `.unitypackage` 文件时，默认路径为 `Assets/<author.name>/<displayName>/`。作者名和显示名都必须是有效的单个文件夹名。名称中间的空格会保留，翻译不会改变路径。

### 可选项

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `unity` | 字符串 | 最低 Unity 主次版本，如 `2022.3`。 |
| `description` | 字符串 | 默认软件包简介。 |
| `author.url` | 网址 | 包作者主页。 |
| `license` | 字符串 | 包的许可证表达式，同时提供对应的许可文件。 |
| `keywords` | 字符串数组 | 描述软件包的关键词。 |
| `dependencies` | 对象 | Unity Package Manager 依赖，以包 ID 为键。 |
| `vpmDependencies` | 对象 | VPM 包 ID 到版本要求的映射，如 `{"nadena.dev.ndmf":">=1.0.0"}`。收录来源还要配置 `vpmRepos`。 |
| `localizations` | 对象 | VRCLearn 扩展。按语言地区覆盖显示名和简介。 |
| `documentationUrl` | 网址 | 文档链接，默认指向仓库 README。 |
| `changelogUrl` | 网址 | 更新日志链接，默认指向该版本的 GitHub Release。 |
| `licensesUrl` | 网址 | 许可链接。打包的 `LICENSE` 与仓库根目录文件一致时，默认指向该标签的根目录许可文件。注意复数拼写。 否则，若包内 README.md 与根目录文件一致且含有 `## License` 标题，则链接到对应标签下的该章节。 |

### 自动生成项

| 字段 | 生成规则 |
| --- | --- |
| `url` | 构建器写入该 Release 的 ZIP 直链，覆盖输入值。 |
| `repository.type`、`repository.url`、`repository.revision` | 构建时传入提交号后，重写来源对象，包含 Git 类型、克隆地址与完整提交号。 |
| `sourceRevision` | 对应源码提交号。外部产物如含此字段，须与工作流检出的提交一致。 |
| `zipSHA256` | 列表记录的 ZIP 摘要。源清单含此字段会导致打包失败。外部 VPM 索引保留上游记录。 |

## source.json

两个模板都从仓库根目录读取。缺失时跳过网站构建，存在却无效时构建失败。[列表指南](listing.md)提供可用的最小配置。

### 列表身份

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `name` | 必填字符串 | 默认列表名称。 |
| `id` | 必填字符串 | 列表的稳定身份。修改后派生的单包列表 ID 也会改变。 |
| `url` | 必填 HTTPS 网址 | 完整的公开 `index.json` 地址，用于复制与添加列表。 |
| `author` | 必填对象 | 列表维护者，与包作者分开设置。 |
| `author.name` | 必填字符串 | 列表维护者名称，输出为索引中的 `author` 字符串。 |
| `author.url` | HTTPS 网址 | 维护者主页，输出为索引中的 `authorUrl`。 |
| `author.email` | 可选字符串 | 列表维护者的公开联系邮箱。 |
| `description` | 字符串 | 默认列表简介。 |
| `localizations` | 对象 | VRCLearn 扩展。按语言地区覆盖标题和简介。 |

### 软件包来源

至少配置一种来源。多个来源可组合使用。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `githubRepos` | 数组 | 每项为 `Owner/Repo` 字符串，或同时包含以下两项的筛选对象。 |
| `githubRepos[].repo` | 字符串 | GitHub 仓库名，包含所有者。 |
| `githubRepos[].packages` | 字符串数组 | 只收录这些包 ID，不能为空。 |
| `packages` | 对象数组 | 直接指定 ZIP 来源，每项须含以下两项。 |
| `packages[].name` | 字符串 | ZIP 内清单应匹配的包 ID。 |
| `packages[].releases` | 网址数组 | 非空的 HTTPS 下载直链列表，每个版本对应一个 ZIP。 |
| `vpmRepos` | 对象数组 | 外部索引来源，每项须含以下两项。 |
| `vpmRepos[].url` | HTTPS 网址 | 上游 VPM 索引地址。 |
| `vpmRepos[].packages` | 字符串数组 | 明确指定收录的包 ID，不能为空，不自动引入依赖。 |
| `stableOnly` | 布尔值 | 默认 `false`。开启后跳过 GitHub 标记的预发布，并过滤所有来源中的预发布版本。 |

### 网站与链接

以下均为可选项。保留页头按钮时使用下面的片段。

```json
{
    "infoLink": {
        "url": "https://github.com/Alice/MyTool",
        "text": "Source and documentation"
    }
}
```

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `infoLink` | 对象 | 页头信息按钮。删除整个对象即可隐藏。更换包来源或作者网址不会改变按钮目标。 |
| `infoLink.url` | HTTPS 网址 | GitHub 域名使用 GitHub 图标，其他域名使用网站图标。 |
| `infoLink.text` | 字符串 | 悬停提示和无障碍标签。只有网址时按钮隐藏。内置文案 `Source and documentation` 支持界面翻译。 |
| `bannerUrl` | 字符串 | 默认横幅，展示区域比例为 5∶1。 |
| `bannerDarkUrl` | 字符串 | 深色横幅，依赖默认横幅。 |
| `faviconUrl` | 字符串 | 默认网站图标。 |
| `faviconDarkUrl` | 字符串 | 深色网站图标，依赖默认图标。 |
| `theme` | 对象 | Material 3 深浅主题设置。 省略或填写 `{}` 时使用 `#6CB6FF` 和 `vibrant`。 |
| `theme.color` | 字符串 | 主题对象非空时必填。使用六位十六进制种子色（`#RRGGBB`）。 |
| `theme.variant` | 字符串 | 配色方案，默认 `tonal-spot`。详见[网站外观](listing.md#外观)。 |

<a id="theme-variants"></a>

### 网站配色方案

VPM 构建器接受以下 9 个 `theme.variant` 值。

`tonal-spot`, `fidelity`, `monochrome`, `neutral`, `vibrant`, `expressive`, `content`, `rainbow`, `fruit-salad`

Package Maker 1.0.0 默认写入 `tonal-spot`，选择 Vibrant 时写入 `vibrant`。要使用其他方案，可修改 `source.json` 的 `theme` 对象。下例为网站启用 `expressive`，已有的 README 按钮 SVG 不会自动更新。

```json
{
    "theme": {
        "color": "#6CB6FF",
        "variant": "expressive"
    }
}
```

### 翻译覆盖

| 位置 | 字段 | 覆盖内容 |
| --- | --- | --- |
| `package.json` | `localizations.zh-CN.displayName` | 包显示名 |
| `package.json` | `localizations.zh-CN.description` | 包简介 |
| `source.json` | `localizations.zh-CN.name` | 列表标题 |
| `source.json` | `localizations.zh-CN.description` | 列表简介 |

只改默认字段时，原来的翻译仍可覆盖新名称。详见[本地化扩展](vpm-localization.md)。

## 生成的索引

完整列表位于 `index.json`，所有来源合并后的记录位于 `packages.<包 ID>.versions.<版本>`。注意，输入的 `packages` 是直链配置数组，输出的同名字段是映射。每个 `<包 ID>/index.json` 具有派生的独立 ID 和网址，仅包含该包的各版本。

---

[文档目录](README.md) · [English](../en-US/fields.md) · [日本語](../ja-JP/fields.md) · [한국어](../ko-KR/fields.md) · [繁體中文](../zh-TW/fields.md)
