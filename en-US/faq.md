# Troubleshooting

## A green workflow produced no website

Check the build summary. A missing root `source.json` skips the site. A catalog whose only sources are GitHub repositories waiting for their first public release can also skip deployment. An invalid file fails validation. Check [sources and catalog identity](fields.md#sourcejson), then run **Build VPM listing** from the default branch.

## The website still shows the example name or opens the template

Change or remove the overrides in **both** manifests, including `en-US`. Package names use `displayName` and catalog titles use `name`. Change `infoLink.url` separately or remove `infoLink`. Provide `infoLink.text` to show the button. [Check translation priority](vpm-localization.md).

A catalog rebuild picks up root configuration edits. Package metadata comes from a published version. Inspect that release's actual manifest before publishing a correction.

## Manual dispatch produced files but no release

Manual dispatch verifies the build. Publication requires a new stable tag such as `1.0.0` matching the manifest and dated changelog entry. Check [the release checklist](package.md). If only deployment failed, rerun the site workflow and leave the tag in place.

## A download or dependency is missing

A ZIP can be listed without a manual import file. For GitHub releases, attach a matching `.unitypackage` with the same filename stem to offer both downloads. The single-package button adds only that package's catalog. Check `vpmDependencies` and make sure the user has a source for every dependency. [Select external packages](listing.md#select-packages-from-another-vpm-catalog) where appropriate.

---

[All guides](README.md) · [日本語](../ja-JP/faq.md) · [한국어](../ko-KR/faq.md) · [繁體中文](../zh-TW/faq.md) · [简体中文](../zh-CN/faq.md)
