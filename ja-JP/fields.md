# パッケージとカタログのフィールド

VRCLearn のワークフローで必要な項目を示します。テンプレートを複製したら、両方の JSON で大文字と小文字を区別せずに `vrclearn` を検索し、作者、翻訳、リンクを確認してください。

## package.json

既定の場所は `Packages/<package-id>/package.json` です。[公開ガイド](package.md)の最小構成を示します。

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

### 公開時の必須項目

| フィールド | 型 | 用途 |
| --- | --- | --- |
| `name` | 文字列 | 依存関係と添付ファイル名に使う固定 ID。ドット区切りで 2 区間以上。各区間は英小文字か数字で始め、以降はハイフンとアンダースコアも使えます。 |
| `version` | 文字列 | 安定版の `X.Y.Z`。複数桁の先頭に 0 を付けず、タグと変更履歴に合わせます。 |
| `displayName` | 文字列 | 既定の表示名。手動インポート先のフォルダー名にもなります。 |
| `author` | オブジェクト | パッケージの作者。次の 2 項目が必要です。 |
| `author.name` | 文字列 | 作者名。手動インポート先の親フォルダー名です。 |
| `author.email` | 必須の文字列 | パッケージ作者の連絡先メールアドレス。配布するマニフェストに公開されます。 |

Unity で `.unitypackage` を手動インポートする場合の既定のパスは `Assets/<author.name>/<displayName>/` です。各名前は単一のフォルダー名として有効である必要があります。名前の途中の空白は保持され、翻訳はパスに影響しません。

### 任意項目

| フィールド | 型 | 用途 |
| --- | --- | --- |
| `unity` | 文字列 | Unity の最低メジャー・マイナーバージョン。例は `2022.3`。 |
| `description` | 文字列 | 既定のパッケージ説明。 |
| `author.url` | URL | 作者のウェブサイト。 |
| `license` | 文字列 | ライセンス表記。対応するライセンスファイルも同梱します。 |
| `keywords` | 文字列配列 | パッケージを表すキーワード。 |
| `dependencies` | オブジェクト | パッケージ ID をキーとする Unity Package Manager の依存関係。 |
| `vpmDependencies` | オブジェクト | VPM の ID とバージョン条件。例は `{"nadena.dev.ndmf":">=1.0.0"}`。外部の配布元を掲載するには `vpmRepos` も設定します。 |
| `localizations` | オブジェクト | VRCLearn 拡張。言語と地域ごとに表示名と説明を上書きします。 |
| `documentationUrl` | URL | ドキュメントの URL。既定はリポジトリの README。 |
| `changelogUrl` | URL | 変更履歴。既定は該当バージョンの GitHub Release。 |
| `licensesUrl` | URL | ライセンスへのリンク。同梱の `LICENSE` がルートのものと一致すれば、既定で当該タグのファイルを参照します。 それ以外の場合、同梱の README.md がルートのものと一致し、`## License` 見出しがあれば、該当タグのその節にリンクします。 |

### 自動生成される項目

| フィールド | 生成規則 |
| --- | --- |
| `url` | Release の ZIP への直接リンクで入力値を上書きします。 |
| `repository.type`、`repository.url`、`repository.revision` | コミットを指定すると、Git の種別、クローン URL、完全なコミット SHA で置き換えます。 |
| `sourceRevision` | ソースのコミット SHA。外部の成果物に含める場合、チェックアウトしたコミットと一致させます。 |
| `zipSHA256` | カタログに記録する ZIP のハッシュ。入力マニフェストには指定できません。外部 VPM の記録は保持されます。 |

## source.json

両テンプレートともルートから読み取ります。ファイルがなければサイト生成を省略し、不正な内容なら失敗します。[最小構成](listing.md)を参照してください。

### カタログの識別情報

| フィールド | 型 | 用途 |
| --- | --- | --- |
| `name` | 必須の文字列 | 既定のカタログ名。 |
| `id` | 必須の文字列 | 固定のカタログ ID。変更すると個別カタログの ID も変わります。 |
| `url` | 必須の HTTPS URL | コピーと登録に使う公開 `index.json` の完全な URL。 |
| `author` | 必須のオブジェクト | カタログの管理者。パッケージ作者とは別に設定します。 |
| `author.name` | 必須の文字列 | 管理者名。インデックスの `author` には文字列として出力します。 |
| `author.url` | HTTPS URL | 管理者のウェブサイト。出力先は `authorUrl` です。 |
| `author.email` | 任意の文字列 | カタログ管理者の公開連絡先メールアドレス。 |
| `description` | 文字列 | 既定のカタログ説明。 |
| `localizations` | オブジェクト | VRCLearn 拡張。言語と地域ごとにタイトルと説明を上書きします。 |

### パッケージの配布元

少なくとも 1 つ指定します。組み合わせて使えます。

| フィールド | 型 | 用途 |
| --- | --- | --- |
| `githubRepos` | 配列 | 各要素は `Owner/Repo` 文字列、または次の 2 項目を持つオブジェクト。 |
| `githubRepos[].repo` | 文字列 | 所有者を含む GitHub リポジトリ名。 |
| `githubRepos[].packages` | 文字列配列 | 掲載するパッケージ ID を 1 件以上指定します。 |
| `packages` | オブジェクト配列 | 直接ダウンロード。各要素に次の 2 項目が必要です。 |
| `packages[].name` | 文字列 | ZIP 内のマニフェストと一致するパッケージ ID。 |
| `packages[].releases` | URL 配列 | バージョンごとに 1 件の HTTPS 直リンク。空配列は使えません。 |
| `vpmRepos` | オブジェクト配列 | 外部インデックス。各要素に次の 2 項目が必要です。 |
| `vpmRepos[].url` | HTTPS URL | 上流の VPM インデックス URL。 |
| `vpmRepos[].packages` | 文字列配列 | 掲載する ID を 1 件以上指定します。依存パッケージは自動追加されません。 |
| `stableOnly` | 真偽値 | 既定は `false`。有効にすると GitHub でプレリリースに指定したリリースと、全配布元のプレリリース版を除外します。 |

### サイトとリンク

すべて任意です。ヘッダーボタンを表示するには次のように設定します。

```json
{
    "infoLink": {
        "url": "https://github.com/Alice/MyTool",
        "text": "Source and documentation"
    }
}
```

| フィールド | 型 | 用途 |
| --- | --- | --- |
| `infoLink` | オブジェクト | ヘッダーの情報ボタン。オブジェクトを削除すると非表示になります。配布元や作者 URL の変更は反映されません。 |
| `infoLink.url` | HTTPS URL | GitHub ドメインには GitHub アイコン、その他にはウェブサイトアイコンを使います。 |
| `infoLink.text` | 文字列 | ツールチップとアクセシビリティ用のラベル。URL だけでは非表示です。`Source and documentation` は翻訳に対応します。 |
| `bannerUrl` | 文字列 | 既定のバナー。表示領域は 5:1 です。 |
| `bannerDarkUrl` | 文字列 | ダーク用バナー。`bannerUrl` が必要です。 |
| `faviconUrl` | 文字列 | 既定のサイトアイコン。 |
| `faviconDarkUrl` | 文字列 | ダーク用アイコン。`faviconUrl` が必要です。 |
| `theme` | オブジェクト | Material 3 のライト・ダークテーマ設定。 省略時または `{}` の場合は `#6CB6FF` と `vibrant` を使用します。 |
| `theme.color` | 文字列 | 空でないテーマでは必須です。6 桁の 16 進数（`#RRGGBB`）で指定します。 |
| `theme.variant` | 文字列 | 既定は `tonal-spot`。[外観](listing.md#外観)を参照してください。 |

<a id="theme-variants"></a>

### サイトの配色

VPM ビルダーの `theme.variant` には次の 9 種類を指定できます。

`tonal-spot`, `fidelity`, `monochrome`, `neutral`, `vibrant`, `expressive`, `content`, `rainbow`, `fruit-salad`

Package Maker 1.0.0 は既定で `tonal-spot`、Vibrant を選ぶと `vibrant` を書き込みます。他の配色を使うには `source.json` の `theme` を編集します。次の例ではサイトに `expressive` を適用します。既存の README のボタン SVG は変わりません。

```json
{
    "theme": {
        "color": "#6CB6FF",
        "variant": "expressive"
    }
}
```

### 翻訳の優先順位

| 場所 | フィールド | 上書きする内容 |
| --- | --- | --- |
| `package.json` | `localizations.zh-CN.displayName` | パッケージの表示名 |
| `package.json` | `localizations.zh-CN.description` | パッケージの説明 |
| `source.json` | `localizations.zh-CN.name` | カタログのタイトル |
| `source.json` | `localizations.zh-CN.description` | カタログの説明 |

既定値だけを変更すると翻訳に元の名前が残ることがあります。[ローカライズ](vpm-localization.md)も確認してください。

## 生成されるインデックス

完全なカタログは `index.json` にあり、統合した各版の情報は `packages.<id>.versions.<version>` に入ります。入力の `packages` は直リンクの配列、出力はマップです。`<id>/index.json` は独自の ID と URL を持ち、対象パッケージの全バージョンだけを含みます。

---

[ガイド一覧](README.md) · [English](../en-US/fields.md) · [한국어](../ko-KR/fields.md) · [繁體中文](../zh-TW/fields.md) · [简体中文](../zh-CN/fields.md)
