# Package and catalog fields

Use this reference with the [package guide](package.md) or the [listing guide](listing.md). It covers the two templates and the built-in Builder workflows. Required fields below are requirements of these workflows. Other VPM publishers and clients may support different fields.

| To change | Edit |
| --- | --- |
| Package identity, version, dependencies and package row | [`Packages/<package-id>/package.json`](#packagejson) before publishing a version |
| Catalog identity, sources, header link, artwork and theme | [`source.json`](#sourcejson) at the repository root, then rebuild the site |
| Translated names and descriptions | Each file's own [`localizations`](#translations) |

**When copying a template**, search both JSON files for `VRCLearn` and `vrclearn`. Check every translation, author URL and `infoLink.url`. Preview the site in another language. The example names and links are valid data, so they can survive a successful build.

## package.json

The package template selects its embedded package with the `package` input in the [release workflow](workflows.md). Keep its directory name equal to `name`. Here is a minimal manifest for the package guide.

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

### Required for a release

| Field | Type | Purpose |
| --- | --- | --- |
| `name` | string | Stable package ID. Use at least two dot-separated segments. Each starts with a lowercase letter or digit and may also contain hyphens and underscores. Used in dependencies and download filenames. |
| `version` | string | Stable `X.Y.Z`, with no leading zeroes in multi-digit numbers. Match the new Git tag and the dated changelog entry exactly. The catalog can separately index third-party prereleases. |
| `displayName` | string | Default visible name. Also the final folder in a manual import. |
| `author` | object | Package author. Supply both fields below. |
| `author.name` | string | Author shown with the package and parent folder for manual imports. |
| `author.email` | required string | Package author’s contact email address. It appears in the public manifest. |

When you manually import a `.unitypackage` file into Unity, the default path is `Assets/<author.name>/<displayName>/`. In this example, the files go under `Assets/Alice/My Tool/`. Both folder names must be valid single path components. Spaces are preserved. Translations do not change this path. See [workflow inputs](workflows.md#release-packageyml) for overrides.

### Optional package metadata

| Field | Type | Purpose |
| --- | --- | --- |
| `unity` | string | Minimum Unity major and minor version, for example `"2022.3"`. This does not select the editor used to open the project. |
| `description` | string | Default package summary. |
| `author.url` | URL string | Package author's profile or website. |
| `license` | string | License expression shown for the package. Include the corresponding license files in the package or repository root. |
| `keywords` | string array | Terms describing the package, for example `["editor", "avatar"]`. |
| `dependencies` | object | Unity Package Manager dependencies keyed by package ID. |
| `vpmDependencies` | object | VPM package IDs mapped to version constraints, for example `{"nadena.dev.ndmf": ">=1.0.0"}`. This does not add any sources to your catalog. Manual imports do not resolve these dependencies. |
| `localizations` | object | VRCLearn extension. Override `displayName` and/or `description` per locale. |
| `documentationUrl` | URL string | Documentation link. Defaults to the repository README. |
| `changelogUrl` | URL string | Release notes link. Defaults to the version's GitHub Release. |
| `licensesUrl` | URL string | License link. Defaults to the tagged root `LICENSE` when that file matches the packaged `LICENSE`. Note the plural spelling. Otherwise, if the packaged README.md matches the root copy and contains a `## License` heading, the link points to that section in the tagged README. |

### Generated package fields

| Field | Written by | Meaning |
| --- | --- | --- |
| `url` | Release builder | Direct GitHub Release ZIP URL. Builder overwrites a supplied value. Set the author's website in `author.url`. |
| `repository.type`, `repository.url`, `repository.revision` | Release builder with a revision | Git source type, clone URL and full commit SHA. Replaces the input `repository` object. |
| `sourceRevision` | Release builder with a revision | Source commit SHA. If present in a custom artifact, it must match the workflow checkout. |
| `zipSHA256` | Catalog builder for indexed ZIPs | Digest of the finished archive. Omit this field from your source manifest or packaging fails. Imported VPM records retain their upstream metadata. |

The standalone release manifest and the manifest in the ZIP must be byte-identical. For a custom build, see [artifact requirements](workflows.md#publish-a-custom-build).

## source.json

Both templates use this file. Omit it to skip website builds. A malformed file fails the build. Start with the [minimal catalog](listing.md#2-edit-sourcejson).

### Catalog identity

| Field | Type | Purpose |
| --- | --- | --- |
| `name` | required string | Default catalog title. |
| `id` | required string | Stable catalog identity. Choose a unique value distinct from your package IDs. Changing it also changes the generated single-package catalog IDs. |
| `url` | required HTTPS URL | Public address of the full `index.json`, including the correct repository capitalization. Used by copy and add buttons. |
| `author` | required object | Catalog publisher, independent of individual package authors. |
| `author.name` | required string | Publisher shown on the site. Written as the `author` string in the index. |
| `author.url` | optional HTTPS URL | Publisher link. Written as `authorUrl` in the index. |
| `author.email` | optional string | Public contact email address of the catalog maintainer. |
| `description` | optional string | Default catalog summary. |
| `localizations` | optional object | VRCLearn extension. Override `name` and/or `description` per locale. |

### Package sources

Choose at least one source. You can mix all three. Include your own repository explicitly even when it hosts the site.

| Field | Type | Purpose |
| --- | --- | --- |
| `githubRepos` | array | Each entry is an `"Owner/Repo"` string for all packages or an object with both fields below. Reads published GitHub Release assets. Drafts are skipped. |
| `githubRepos[].repo` | string | GitHub repository in `Owner/Repo` form. |
| `githubRepos[].packages` | string array | Nonempty allowlist of exact package IDs for that repository. |
| `packages` | object array | Direct downloads independent of GitHub Releases. Each entry requires both fields below. |
| `packages[].name` | string | Expected package ID in every listed ZIP. |
| `packages[].releases` | URL array | Nonempty list of direct HTTPS ZIP links, one per version. Each ZIP needs a root manifest. |
| `vpmRepos` | object array | Import selected records from published VPM indexes. Each entry requires both fields below. |
| `vpmRepos[].url` | HTTPS URL | Upstream index. Builder reads its records without downloading or verifying the upstream archives. |
| `vpmRepos[].packages` | string array | Nonempty list of exact upstream IDs. Missing packages fail the build. Dependencies are not added automatically. |
| `stableOnly` | boolean | Defaults to `false`. Set to `true` to skip GitHub releases marked as prereleases and filter prerelease versions across all sources. |

For example, declare an NDMF requirement in `package.json` under `vpmDependencies`. To offer NDMF through your own catalog, also [select it in vpmRepos](listing.md#select-packages-from-another-vpm-catalog). The same ID and version cannot have conflicting manifests.

### Website and links

All of these settings are optional. For a header button, include this object in the catalog.

```json
{
    "infoLink": {
        "url": "https://github.com/Alice/MyTool",
        "text": "Source and documentation"
    }
}
```

| Field | Type | Purpose |
| --- | --- | --- |
| `infoLink` | object | Header button. Omit the whole object to hide it. Changing `githubRepos` or `author.url` does not update this target. |
| `infoLink.url` | HTTPS URL | Destination. GitHub hosts get a GitHub icon. Other hosts get a website icon. |
| `infoLink.text` | string | Tooltip and accessible label. A URL alone leaves the button hidden. The built-in label `Source and documentation` supports interface translation. |
| `bannerUrl` | string | Default 5:1 banner. |
| `bannerDarkUrl` | string | Optional dark banner. Requires `bannerUrl`. |
| `faviconUrl` | string | Default browser tab icon. |
| `faviconDarkUrl` | string | Optional dark icon. Requires `faviconUrl`. |
| `theme` | object | Material 3 color settings for both light and dark modes. Omit `theme` or use `{}` to keep `#6CB6FF` and `vibrant`. |
| `theme.color` | string | Required for a nonempty theme. Use a six-digit hex seed (`#RRGGBB`). |
| `theme.variant` | string | Color scheme. Defaults to `tonal-spot`. See [supported variants and image formats](listing.md#appearance). |

Use paths relative to `source.json`, such as `website/banner.png`, or HTTP(S) image URLs. The default image serves both modes when the dark image is omitted.

<a id="theme-variants"></a>

### Website color schemes

The VPM builder accepts nine values for `theme.variant`.

`tonal-spot`, `fidelity`, `monochrome`, `neutral`, `vibrant`, `expressive`, `content`, `rainbow`, `fruit-salad`

Package Maker writes your selection to `theme.variant` and uses the same scheme for the README buttons. The default is `tonal-spot`. The example below selects **Expressive**. Editing `source.json` later changes the site but leaves existing SVGs unchanged.

```json
{
    "theme": {
        "color": "#6CB6FF",
        "variant": "expressive"
    }
}
```

## Translations

The site uses the matching locale's value for each translated field. Omit a field to keep its original text. Delete the entire `localizations` object if you have no translations. Changing only the top-level name can leave **every translated language** showing the template name, including English.

| File | Example field | Overrides |
| --- | --- | --- |
| `package.json` | `localizations.zh-CN.displayName` | Package name shown in the interface |
| `package.json` | `localizations.zh-CN.description` | Package description |
| `source.json` | `localizations.zh-CN.name` | Catalog title |
| `source.json` | `localizations.zh-CN.description` | Catalog description |

Use a language and region such as `en-US` or `zh-CN`. See [localization rules and examples](vpm-localization.md) for validation and matching.

## Generated indexes

Builder writes the full catalog to `index.json`. In the output, `packages` is a map at `packages.<package-id>.versions.<version>` containing the merged manifests from all sources. Each `<package-id>/index.json` has its own derived ID and URL and includes only that package's versions. Adding a single-package index does not add separate catalogs for dependencies.

---

[All guides](README.md) · [日本語](../ja-JP/fields.md) · [한국어](../ko-KR/fields.md) · [繁體中文](../zh-TW/fields.md) · [简体中文](../zh-CN/fields.md)
