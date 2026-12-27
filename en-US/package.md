# Publish a Unity package

Use [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package) for a new public package and its website. Already publishing ZIPs? The [listing template](listing.md) works with them directly.

See the [package and catalog field reference](fields.md) for required values, VRCLearn extensions and fields generated during release.

## 1. Make the package yours

1. Select **Use this template → Create a new repository**. Clone your new repository and add its root to Unity Hub. The template targets Unity 2022.3.22f1.
2. Open **Tools → VRCLearn → Package Maker**. For this example, use package ID `com.alice.mytool` and version `1.0.0`. Enter a display name, description, author and public email. Keep the ID stable after release.

### Package Maker

Package Maker uses your system language by default. To switch languages, use the menu in the upper-right corner of the window. Package Maker remembers your choice.

- **Create package** — Start a new package with Editor, Runtime or both. Enable **Generate asmdefs** to create assembly definitions.
- **Convert assets** — Select an imported folder under `Assets/`. The tool moves the folder and its `.meta` files, separating Editor content from runtime assets. Disable **Generate asmdefs** if the folder contains an `.asmdef` or `.asmref`. If the folder contains C# scripts, wait for Unity to finish recompiling after the move. Check hardcoded paths and assembly references.

1. In your template copy, enable **Initialize repository**. Enter `Alice/MyTool` and a theme color such as `#6CB6FF`. Leave this option off to create only the package, without changing repository settings.
2. Choose one of nine schemes under **Theme scheme**. The default is **Tonal Spot**. See [all nine website schemes](fields.md#theme-variants).
3. **Review changes** — Check the proposed moves and replacements. Initialization updates Git rules and the release target, writes `source.json` and replaces the changelog, README and guide in the template with a new changelog and five sets of starter documents. Save any work you need first. There is no backup or Undo.

    With repository initialization enabled, review the proposed changes to `ProjectSettings/ProjectSettings.asset`. Package Maker updates only fields that still have their template defaults.

    - The author and display name become the company and product names, respectively.
    - The Windows package name uses up to the first 50 characters of the package ID with `_` replaced by `-`. The Windows description uses the package description or, if blank, the display name.

4. **Apply changes** — Wait for Unity to register the new package and compile successfully. Choose **Finish and remove Package Maker** to start removal. Once Unity finishes recompiling, Package Maker permanently deletes the entire embedded tool folder, including local edits. To keep it, clear **Remove Package Maker after setup** before applying or close the result window.

### Check the generated README files

Each of the five READMEs includes a version badge and three buttons. **VPM** opens the package site, **UnityPackage** opens the latest release, and **Git** jumps to the Unity installation instructions and the Git URL for your package. Check the badge and download link after the first public release.

Package Maker writes light and dark button colors to `docs/assets/buttons/<locale>/` during initialization. Keep these SVGs in Git. Removing the tool leaves them in place. If you change `source.json` later, update the SVGs separately to match the site.

### README layout and artwork

Under **Initialize repository**, **README layout** defaults to **Title and banner**, with the package name above the banner. Choose **Title only** to hide the banner or **Banner only** if the artwork includes the name.

Add optional artwork before initialization. Use `docs/assets/icon.svg` or `docs/assets/icon.png` for the shared 84 px icon and `docs/assets/banners/<locale>.svg` or `docs/assets/banners/<locale>.png` for each full-width banner. SVG takes priority when both formats exist. Place usage demos in `docs/assets/demos/<locale>/demo.svg`. Replace `<locale>` with a language code such as `en-US`. Languages without a banner show the package name. Missing icons and demos are omitted.

The English page is `README.md`. The other four pages use `docs/README.<locale>.md`. Each page links to `docs/guide.<locale>.md` and its `#installation` section. Keep the installation anchor when translating the heading.

Package Maker checks for files during initialization. For an existing repository, edit the image links directly. For example, link to `docs/assets/banners/en-US.svg` from the English README and `assets/banners/ja-JP.svg` from the Japanese README. Commit the files with the pages that reference them. Keep your existing package ID, Unity GUIDs, release history and catalog sources.

### Manual setup for an existing package

If you skipped initialization, put your package in `Packages/com.alice.mytool/` and set its manifest’s `name` to `com.alice.mytool`. Keep existing GUIDs. Create your own package separately from the tool.

In the template, change the package rule in `Packages/.gitignore` to `!/com.alice.mytool/` and set `package` in `.github/workflows/release-package.yml` to `Packages/com.alice.mytool`.

Without an explicit `package` path, the builder requires exactly one candidate under `Packages/`. In a Git checkout it skips ignored, untracked dependencies. See [workflow inputs](workflows.md).

### Before previewing

Before previewing either setup, review [manifest fields](fields.md), dependencies, translations, licenses and release notes. Manual imports use `Assets/<author.name>/<displayName>`. Use valid folder names. Check the Console and commit the package, its `.meta` files, the updated lock file and repository changes. Push your branch for the preview.

For package releases without a website, omit the root `source.json` and skip Pages setup. The site workflow reports a skip and leaves any previously deployed site online.

For a website, review the root `source.json` before publishing. Set a unique catalog ID, its name, author, description and public index URL. Check that `githubRepos` contains your repository, such as `["Alice/MyTool"]`. Update or remove the sample catalog translations and artwork. Set [`infoLink.url` and `infoLink.text`](fields.md#website-and-links) to point the header button to your project, or remove the entire `infoLink` object. Changing `githubRepos` leaves this button unchanged. Every catalog uses this file, even when it lists just one package. When your repository is the only source, until the first public release, the workflow checks the configuration and skips deployment. The first release triggers another build.

## VPM project dependencies

Commit `Packages/vpm-manifest.json` to share the development project’s dependencies and locked versions. Leave downloaded package directories out of Git. Declare what users need in `vpmDependencies` in your package’s `package.json`.

## 2. Preview the downloadable files

On GitHub select **Actions → Build and publish a VPM package → Run workflow** on your branch. Download the artifact from the completed run. A manual run never creates a tag or publishes a release.

With a root `source.json`, the template also checks that the website can index the finished ZIP before publishing. Use [language and region tags](vpm-localization.md) such as `en-US` for translations. Keep the ZIP within 64 MiB and the generated manifest within 1 MiB.

| File | Purpose |
| --- | --- |
| `com.alice.mytool-1.0.0.zip` | The VPM archive, with `package.json` at its root |
| `com.alice.mytool-1.0.0.unitypackage` | Manual import under `Assets/Alice/My Tool/` for author Alice and display name My Tool |
| `package.json` | Exactly the manifest inside the ZIP |
| `SHA256SUMS.txt` | SHA-256 digests for the other three files |

Choose one installation format for a Unity project. Remove a manual copy before switching to VPM so the same GUIDs are not imported twice. Manual imports do not install VPM dependencies.

The build includes the package directory, plus README, changelog and license documents from the repository root where missing. Dotfiles and `node_modules` are excluded. Unity's hidden `~` directories such as `Samples~` stay in the ZIP and are omitted from manual imports. The builder rejects links, duplicate GUIDs and missing Unity asset metadata. Keep private files outside the package directory.

## 3. Publish a version

1. Set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. Your repository must allow the publishing workflow to create releases and dispatch the listing workflow.
2. Use a stable version such as `1.0.0` in `package.json`. Include one matching entry in `CHANGELOG.md`, with a real release date and nonempty notes.

```markdown
## [1.0.0] - 2026-12-18

### Added

- Open My Tool from the Unity Tools menu.
```

3. Commit these files to the default branch. Create and push a new tag named exactly `1.0.0` at that commit. Omit the `v` prefix. The tag triggers publication.
4. Check **Releases** for the four attachments and matching notes, then **Actions → Build VPM listing** for a successful deployment. For `Alice/MyTool`, the default site is `https://alice.github.io/MyTool/` and the VPM URL is `https://alice.github.io/MyTool/index.json`.

The release job verifies the tag and files, uploads missing files to its own draft and publishes it only after verifying all four remote assets. It refuses to replace an existing mismatched release. If only Pages failed, rerun **Build VPM listing** from the default branch. Do not move a published tag to retry a deployment.

## Website appearance

Edit the [catalog configuration](listing.md) to add other GitHub repositories, external ZIPs or [selected packages from VPM catalogs](listing.md#select-packages-from-another-vpm-catalog). Set the [banner, favicon and colors](listing.md#appearance) there. Images live under `website/` and stay outside the Unity package.

[Workflow reference](workflows.md) · [Local builds](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md) · [VPM package format](https://vcc.docs.vrchat.com/vpm/packages/)

---

[All guides](README.md) · [日本語](../ja-JP/package.md) · [한국어](../ko-KR/package.md) · [繁體中文](../zh-TW/package.md) · [简体中文](../zh-CN/package.md)
