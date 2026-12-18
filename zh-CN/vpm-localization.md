# VRCLearn 本地化扩展

列表维护者为列表提供翻译，包作者为各版本提供翻译。所有语言共用一份索引。其他字段见[字段参考](fields.md)。

## 填写翻译

根目录 `source.json` 中可以只翻译列表简介。下例展示相关字段。

```json
{
    "name": "Example Package Listing",
    "description": "Browse packages for Unity.",
    "localizations": {
        "zh-CN": {
            "description": "浏览适用于 Unity 的软件包。"
        }
    }
}
```

软件包 `package.json` 中通过 `displayName` 翻译显示名。保持 `name` 作为稳定包 ID。

```json
{
    "name": "com.example.tools",
    "version": "1.2.0",
    "displayName": "VRCLearn Avatar Example",
    "description": "Tools for Unity projects.",
    "localizations": {
        "zh-CN": {
            "displayName": "VRCLearn Avatar Example"
        },
        "ja-JP": {
            "displayName": "VRCLearn アバターサンプル"
        }
    }
}
```

每个语言条目至少包含一个允许的非空字符串字段。没有翻译时省略字段或整个 `localizations`。语言标签采用包含语言和地区的 BCP 47 形式，如 `zh-CN`、`ja-JP`、`en-US`。仅写 `en` 或 `zh-Hant` 缺少地区。键名忽略大小写，不能同时使用 `en-US` 和 `en-us`。重复键、无效标签和不支持的字段会导致生成失败。

## 选择显示文本

每个字段单独匹配。先忽略大小写查找完整标签，再查找仅地区不同的条目。后者按完整标签的 ASCII 小写形式排序，使用第一个提供该字段的条目。文字系统等其他子标签仍要一致。最后使用默认字段。没有包显示名时显示包 ID，缺失简介时省略简介。

例如，`en-GB` 可以使用本地区的名称和 `en-US` 的简介。`zh-Hant-TW` 可以使用 `zh-Hant-HK` 的缺失字段。

## 让更改生效

列表翻译位于索引顶层，修改后重新构建网站。软件包翻译来自对应发布版本的清单，修正后发布新版本并刷新索引。若导入其他 VPM 列表，则保留来源清单。只改仓库里的包清单不会改变已发布版本。

---

[文档目录](README.md) · [English](../en-US/vpm-localization.md) · [日本語](../ja-JP/vpm-localization.md) · [한국어](../ko-KR/vpm-localization.md) · [繁體中文](../zh-TW/vpm-localization.md)
