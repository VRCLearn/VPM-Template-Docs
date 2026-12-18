# ワークフロー

両テンプレートは [VPM-Builder-Action](https://github.com/VRCLearn/VPM-Builder-Action) をジョブの `uses` から呼び出します。ビルダーはワークフローと同じリポジトリの同じコミットからコードを取得します。

## build-listing.yml

呼び出し元の既定ブランチでのみ実行します。Pages の公開元を GitHub Actions にします。ビルドに必要な権限は `contents: read` で、出力は `ready`、`artifact_name`、`artifact_id` です。テンプレート側のデプロイジョブには `actions: read`、`pages: write`、`id-token: write` が必要です。同じ実行内の成果物の名前と ID を照合します。

| 入力 | 既定値 | 用途 |
| --- | --- | --- |
| `index-script` | 内蔵ビルダー | 独自の Python スクリプトのリポジトリ相対パス。`--output PATH` と読み取り専用トークンを渡すため、信頼できるコードを使います。 |
| `config-flag` | 省略 | 設定パスを渡すフラグ。例は `--config`。 |
| `indent` | `4` | 独自インデックスのローカライズ後の JSON インデント。 |

リリースイベントや、既定ブランチでの `source.json`、`website/`、サイトワークフローの変更で更新します。毎日のチェックは公開中の `site.sha256` と比較し、変更がなければデプロイを省略します。手動実行では準備済みサイトを再デプロイします。定期実行を止めるにはリポジトリ変数 `VPM_SCHEDULED_REFRESH` を `false` にします。

独自の公開処理で `GITHUB_TOKEN` を使う場合は、既定ブランチで一覧のビルドを明示的に起動します。起動には `actions: write` が必要です。パッケージテンプレートにはこの処理が含まれます。

## release-package.yml

手動実行は検証のみです。バージョンと一致する新しい安定版タグのプッシュで公開します。ビルドは読み取り専用、公開は `contents: write`、公開後のサイト更新にはさらに `actions: write` が必要です。

| 入力 | 既定値 | 用途 |
| --- | --- | --- |
| `package` | 自動検出 | 例は `Packages/com.alice.mytool`。ルートなら `.` を指定し、成果物はチェックアウト先の外に出力します。 |
| `unity-root` | `Assets/<author.name>/<displayName>` | 手動インポート先。 |
| `root-guid` | 自動生成 | インポート先のルートフォルダーの GUID。 |
| `refresh-listing` | `false` | サイト設定があれば ZIP を検証し、公開後に一覧を更新します。 |
| `artifact-name` | 省略 | 同じ実行内の成果物を使いビルドを省略します。`package`、`unity-root`、`root-guid` とは併用できません。 |

## 独自の成果物を公開する

先行する `build` ジョブで `actions/upload-artifact` を使い、`release-assets/` を `custom-release` という名前でアップロードします。`jobs` に以下を追加し、プレースホルダーを確認済みの完全なコミット SHA に置き換えます。

```yaml
    release:
        needs: build
        permissions:
            contents: write
        uses: VRCLearn/VPM-Builder-Action/.github/workflows/release-package.yml@<full-commit-sha>
        with:
            artifact-name: custom-release
```

成果物のルートには[公開用の 4 ファイル](package.md)だけを置きます。`name` と `version` をマニフェストに合わせ、そのディレクトリで次の順にハッシュを生成します。

```sh
sha256sum "$name-$version.zip" "$name-$version.unitypackage" package.json > SHA256SUMS.txt
```

ZIP のルートには添付ファイルとバイト単位で同じ `package.json` と該当版の記録を含む `CHANGELOG.md` が必要です。`url` は `https://github.com/OWNER/REPO/releases/download/VERSION/NAME-VERSION.zip` とします。`sourceRevision` があればチェックアウトしたコミットと一致させます。

UnityPackage の gzip 内のファイル名は `archtemp.tar` です。各 GUID に `pathname` と `asset.meta` が必要です。インポート内容は作成者が確認してください。公開前に再ダウンロードして検証ジョブのハッシュと照合します。

## 更新方針

公開テンプレートではサイト側がビルダーの `main` を追跡し、パッケージ側は確認済みの 40 桁の SHA に固定します。更新前に変更を確認して手動実行してください。テンプレート自身のワークフローは手動で更新します。長期間利用しなかった場合は定期実行の設定も確認します。

---

[ガイド一覧](README.md) · [English](../en-US/workflows.md) · [한국어](../ko-KR/workflows.md) · [繁體中文](../zh-TW/workflows.md) · [简体中文](../zh-CN/workflows.md)
