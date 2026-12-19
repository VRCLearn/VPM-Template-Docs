# パッケージカタログを作成する

[Template-VPM-Listing](https://github.com/VRCLearn/Template-VPM-Listing) で **Use this template → Create a new repository** を選びます。ここではサイトを `Alice/Catalog`、公開済みのパッケージを `Alice/MyTool` とします。[パッケージテンプレート](package.md)も同じ設定を使います。

**Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選びます。

## 最小構成

ルートの `source.json` を編集します。ID はパッケージとは別に決め、URL ではリポジトリ名の大文字と小文字を区別します。

```json
{
    "name": "Alice's Tools",
    "id": "com.alice.catalog",
    "author": { "name": "Alice" },
    "url": "https://alice.github.io/Catalog/index.json",
    "githubRepos": ["Alice/MyTool"]
}
```

この例ではヘッダーのボタンを省略しています。表示するには `infoLink.url` と `infoLink.text` の両方を設定します。`githubRepos` とは独立しています。翻訳と画像も[確認](fields.md)してください。

## 配布元の選択

複数の配布元を組み合わせられます。自分のリポジトリも明示します。

- **GitHub Releases** は `githubRepos` に指定します。下書きは除外されます。個別のマニフェストと ZIP のダイジェストが揃えば ZIP をダウンロードせずに済みます。不足時は ZIP を読み取ります。不正な添付マニフェストはエラーになります。バージョンはマニフェストから取得します。絞り込みには `{"repo":"Alice/MyTool","packages":["com.alice.mytool"]}` を使います。
- **直接配布** は次の `packages` を最小構成に追加します。各 ZIP のルートにあるマニフェストの ID を指定値に合わせます。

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

**外部 VPM インデックス** は `vpmRepos` で選択します。自分のツールと NDMF を同時に掲載する例です。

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

信頼できる 16 MiB 以下のインデックスを指定します。元のダウンロード先を維持し、上流の ZIP は再検証しません。指定した ID がない場合や同じ ID・バージョンで内容が競合する場合は失敗します。プレリリースを除くには `stableOnly` を `true` にします。

必要なバージョンはパッケージの `vpmDependencies` に書きます。間接依存は自動で掲載されないので、利用者が別の配布元を持たない場合は個別に追加します。

## 外観

`source.json` で `theme` を省略するか `{}` にすると、`#6CB6FF` と `vibrant` が使われます。ライトとダークの配色を変更するには `theme.color` を指定します。配色の既定値は `tonal-spot` です。`theme.variant` だけを指定するとビルドに失敗します。

```json
{
    "theme": {
        "color": "#5F8A62"
    }
}
```

選択肢は `vibrant`、`tonal-spot`、`fidelity`、`monochrome`、`neutral`、`expressive`、`content`、`rainbow`、`fruit-salad` です。

```json
{
    "bannerUrl": "website/banner.png",
    "bannerDarkUrl": "website/banner-dark.png",
    "faviconUrl": "website/favicon.png",
    "faviconDarkUrl": "website/favicon-dark.png"
}
```

画像は HTTP(S) URL または設定ファイルからの相対パスで指定します。ローカル画像は各 8 MiB 以下で、バナーは AVIF・GIF・JPEG・PNG・WebP、アイコンは ICO・PNG に対応します。Unity の `Assets/` と分けて `website/` に置きます。ダーク用には通常画像も必要です。通常画像のみなら両モードで共用します。

## 公開結果

既定のブランチにコミットし、**Actions → Build VPM listing** を確認します。すぐに更新する場合は既定のブランチで手動実行します。

| URL | 内容 |
| --- | --- |
| `https://alice.github.io/Catalog/` | 最新の安定版、なければ最新のプレリリース |
| `https://alice.github.io/Catalog/index.json` | 上部のボタンで追加するカタログ全体 |
| `https://alice.github.io/Catalog/com.alice.mytool/index.json` | 該当パッケージのみのカタログ |

毎日変更を確認し、変更がなければデプロイを省略します。[ワークフロー](workflows.md)と[移行ガイド](migration.md)も参照してください。

---

[ガイド一覧](README.md) · [English](../en-US/listing.md) · [한국어](../ko-KR/listing.md) · [繁體中文](../zh-TW/listing.md) · [简体中文](../zh-CN/listing.md)
