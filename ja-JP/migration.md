# 既存プロジェクトへの導入

既存の公開 ZIP をまとめるだけなら[カタログを作成](listing.md)し、`githubRepos` に配布元を列挙します。既存のタグや添付ファイル、公開処理は変更不要です。

## Pages の URL を維持する

1. 現行のインデックスを保存し、`id`、`url`、パッケージ ID、各バージョン、ダウンロード URL、ハッシュを控えます。デプロイでサイトが置き換わるので他のページの有無も確認します。
2. [一覧ワークフロー](https://github.com/VRCLearn/Template-VPM-Listing/blob/main/.github/workflows/build-listing.yml)とルートの `source.json` を用意します。公開 ID と URL は維持し、配布元を配列で指定します。出力のバージョンマップは入力に使えません。
3. ローカル画像を `website/` に置き、パス、両テーマ、リンク、翻訳を確認します。切り替え時に **Settings → Pages** で **GitHub Actions** を選びます。
4. 切り替え前に[ローカルで検証](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md)し、全バージョンとダウンロード先を比較します。同じサイトに複数のワークフローからデプロイしないでください。
5. 既定ブランチで **Build VPM listing** を実行し、元の URL、個別の URL、ZIP のハッシュを確認します。過去のリリースとタグは保持します。

## 既存のビルドを使う

カタログだけならルートにマニフェストを含む公開 ZIP で十分です。公開も委ねる場合は同じ実行の先行ジョブで[4 ファイル](workflows.md)を用意し、手動検証後に安定版タグをプッシュします。

ルートから `Packages/<id>/` へ移動すると UPM の Git URL が変わります。インストール手順も確認してください。ルートのままなら `package: .` を指定できます。

---

[ガイド一覧](README.md) · [English](../en-US/migration.md) · [한국어](../ko-KR/migration.md) · [繁體中文](../zh-TW/migration.md) · [简体中文](../zh-CN/migration.md)
