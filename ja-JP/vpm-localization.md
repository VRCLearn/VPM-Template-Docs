# VRCLearn のローカライズ拡張

管理者はカタログの翻訳を、作者は各パッケージのバージョンごとの翻訳を提供します。全言語で 1 つのインデックスを共有します。[フィールド一覧](fields.md)も参照してください。

## 翻訳を追加する

ルートの `source.json` でカタログの説明だけを翻訳する例です。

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

`package.json` の表示名には `displayName` を使います。ID の `name` は変更しません。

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

各言語に 1 つ以上の有効な空でない文字列を指定します。翻訳がなければその項目または `localizations` 全体を省略します。言語と地域を含む BCP 47 タグ（`ja-JP`、`en-US`、`zh-CN` など）を使います。`en` や `zh-Hant` は地域がありません。大文字と小文字を区別しないため `en-US` と `en-us` は重複します。重複、不正なタグ、未対応の項目はエラーになります。

## 表示する文字列の選び方

項目ごとに完全一致を優先します。該当項目がなければ、地域だけが異なるタグを ASCII 小文字順に並べ、その項目がある最初の候補を使います。文字体系などの他のサブタグは一致する必要があります。最後に元の値を使い、表示名がなければ ID を表示し、説明がなければ省略します。

例えば `en-GB` の名前と `en-US` の説明を組み合わせられます。`zh-Hant-TW` で欠けている項目には `zh-Hant-HK` を使えます。

## 変更を反映する

カタログの翻訳はインデックスの最上位にあるのでサイトを再生成します。パッケージはリリースごとのマニフェストを使うため、新しいバージョンを公開してインデックスを更新します。外部 VPM の記録は元の値を維持します。

---

[ガイド一覧](README.md) · [English](../en-US/vpm-localization.md) · [한국어](../ko-KR/vpm-localization.md) · [繁體中文](../zh-TW/vpm-localization.md) · [简体中文](../zh-CN/vpm-localization.md)
