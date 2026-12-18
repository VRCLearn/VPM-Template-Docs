# 常见问题

## 工作流通过了，为什么没有网站？

查看构建摘要。缺少根目录 `source.json` 时会跳过建站。如果来源只有尚未公开发布的 GitHub 仓库，也可能跳过部署。无效配置则会报错。核对[列表字段](fields.md#sourcejson)，从默认分支重跑 **Build VPM listing**。

## 为什么还显示示例名，或者点开了模板仓库？

检查两个 JSON 文件中的 `localizations`，包括 `en-US`。包名对应 `displayName`，列表标题对应 `name`。另外替换 `infoLink.url`，提供 `infoLink.text` 才会显示按钮。不需要按钮时删除整个对象。

修改列表翻译后刷新网站。包翻译要检查已发布的实际清单，修正后发布新版本。详见[本地化扩展](vpm-localization.md)。

## 手动运行只得到了附件，为什么没发布？

手动运行用于验证。确认新标签如 `1.0.0` 与清单和带日期的更新日志条目完全一致，参见[发布指南](package.md)。如果只有部署失败，保留原标签并重跑列表工作流。

## 为什么缺少手动下载或依赖？

只有 ZIP 的软件包也能收录。若要提供手动导入，请在同一 GitHub Release 附加同名的 `.unitypackage`。单包按钮只添加该包的索引。检查 `vpmDependencies`，确认每个依赖都有可用来源，按需[收录外部包](listing.md#选择来源)。

---

[文档目录](README.md) · [English](../en-US/faq.md) · [日本語](../ja-JP/faq.md) · [한국어](../ko-KR/faq.md) · [繁體中文](../zh-TW/faq.md)
