# VPM templates

**Start with the repository you already have.** A VPM catalog gives users an index URL they can add to VCC or ALCOMD. A package is the Unity content they install from that catalog.

| Starting point | Next step |
| --- | --- |
| Developing a new Unity package | [Create a package and its site](package.md) in one repository. |
| Public releases already exist | [Create a separate catalog](listing.md) without changing the packages. |
| Keep an existing repository or site address | [Add the workflow in place](migration.md). |

## Find a setting

- [Package fields](fields.md#packagejson) control the package ID, version, dependencies and manual installation path.
- [Catalog fields](fields.md#sourcejson) control which releases appear, the header button, artwork and theme.
- [Localization](vpm-localization.md) explains the VRCLearn extension for translated fields.
- [Workflows](workflows.md) cover permissions, automatic refreshes and custom builds.
- [Troubleshooting](faq.md) covers missing releases, stale translations and download links.

The [Builder development guide](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md) covers local builds and browser tests.

---

[日本語](../ja-JP/README.md) · [한국어](../ko-KR/README.md) · [繁體中文](../zh-TW/README.md) · [简体中文](../zh-CN/README.md)
