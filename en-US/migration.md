# Add a catalog to an existing project

If you only need an additional catalog, use the [listing template](listing.md) and point `githubRepos` at the existing package repositories. Their tags, archives and publishing jobs can stay as they are.

## Keep an existing Pages address

1. Save the current public index and record its exact `id`, `url`, package IDs, versions, download URLs and checksums. Check what else the Pages deployment serves. A new deployment replaces the site at that address.
2. Prepare the [listing workflow](https://github.com/VRCLearn/Template-VPM-Listing/blob/main/.github/workflows/build-listing.yml) and a root [source.json](listing.md). Preserve the public ID and URL. Recreate the sources explicitly. A generated index contains version records, while the input uses source arrays.
3. Move local images into `website/` and update their paths. Check both themes, the contact link and all translations. Choose **Settings → Pages → GitHub Actions** when ready to switch.
4. Before switching, [build locally](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md) and compare the full set of package versions and download targets. Resolve discrepancies before deployment. Avoid two workflows deploying to the same Pages site.
5. Run **Build VPM listing** on the default branch. Verify the original index URL, a single-package URL and a ZIP digest. Keep existing releases and tags intact.

## Keep a custom package build

For a listing alone, public ZIPs with a root package manifest are sufficient. To delegate publication as well, supply the [four release files](workflows.md#publish-a-custom-build) from a previous job in the same workflow run. Test with manual dispatch before creating a new stable version tag.

Moving a package from the repository root into `Packages/<id>/` changes the Git URL required by UPM. Check your installation instructions before changing the directory. Builder also accepts an explicit `package: .` for a root package.

---

[All guides](README.md) · [日本語](../ja-JP/migration.md) · [한국어](../ko-KR/migration.md) · [繁體中文](../zh-TW/migration.md) · [简体中文](../zh-CN/migration.md)
