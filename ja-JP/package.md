# Unity パッケージを公開する

ここでは `Alice/MyTool` を例に、パッケージと配布サイトを同じリポジトリで管理します。すでに ZIP を公開している場合は[カタログだけを作成](listing.md)できます。

## プロジェクトの準備

1. [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package) で **Use this template → Create a new repository** を選び、公開リポジトリを作成します。クローンして Unity Hub でルートを開きます。サンプルの Unity バージョンは 2022.3.22f1 です。
2. **Tools → VRCLearn → Package Example** でバージョンを確認し、Unity を閉じます。
3. `Packages/com.vrclearn.example` を `Packages/com.alice.mytool` に変更し、中の `package.json` の `name` も `com.alice.mytool` にします。公開後は ID を維持します。
4. [フィールド一覧](fields.md)に沿って表示名、説明、作者、公開用メールアドレス、URL、バージョン、キーワード、ライセンスを変更します。`en-US` を含む `localizations` も更新または削除し、必要なら `vpmDependencies` を指定します。
5. スクリプト、アセンブリ、名前空間を自分のものに置き換えます。新しいアセットは Unity で GUID を生成し、`.meta` もコミットします。既存のパッケージを移行する場合は元の GUID を維持します。
6. 再度開いて Console、アセンブリ、`Packages/packages-lock.json` を確認します。README、ライセンス、`CHANGELOG.md` を更新し、既定のブランチにコミットします。

パッケージ名を変えたら、`Packages/.gitignore` と `.github/workflows/release-package.yml` の `package` にある `com.vrclearn.example` も置き換えます。前者は Git に含めるソース、後者は公開するパッケージを指定します。

`package` を省略する場合、`Packages/` 内の候補は 1 つに限ります。Git リポジトリでは無視対象の未追跡の依存パッケージを除外します。[ワークフロー](workflows.md)も参照してください。

## 開発プロジェクトの VPM 依存関係

開発用の依存関係と固定バージョンを共有するには `Packages/vpm-manifest.json` をコミットします。ダウンロードしたパッケージのフォルダーは Git に含めません。利用者に必要な依存関係は、配布するパッケージの `package.json` の `vpmDependencies` に記載します。

## サイトの設定

ルートの `source.json` でカタログの名前、ID、作者、公開 URL を設定し、`githubRepos` を `["Alice/MyTool"]` にします。[最小構成](listing.md)を参考に画像、翻訳、`infoLink` も変更するか削除してください。リポジトリ名を変えても自動では更新されません。

**Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選びます。サイトが不要なら `source.json` を削除して Pages の設定を省略できます。公開済みのサイトは残ります。

## 成果物の確認

**Actions → Build and publish a VPM package → Run workflow** で手動実行します。公開は行われません。成果物をダウンロードして展開します。

| ファイル | 確認項目 |
| --- | --- |
| `com.alice.mytool-1.0.0.zip` | ルートにマニフェストがあり、64 MiB 以下 |
| `com.alice.mytool-1.0.0.unitypackage` | 作者 Alice、表示名 My Tool の場合は `Assets/Alice/My Tool/` に展開 |
| `package.json` | ZIP 内とバイト単位で一致し、1 MiB 以下 |
| `SHA256SUMS.txt` | 他の 3 ファイルの SHA-256 |

不足する README、変更履歴、ライセンスはリポジトリのルートから補われます。隠しファイルと `node_modules` は除外され、`Samples~` などは ZIP のみに含まれます。非公開のファイルはパッケージの外に置きます。同じプロジェクトでインストール方法を併用しないでください。手動インポートでは VPM の依存関係は解決されません。

## 公開と確認

バージョンを `1.0.0` にし、変更履歴に該当バージョンの項目を 1 件だけ記載します。日付と内容を実際のものに変更してください。

```markdown
## [1.0.0] - 2026-12-18

### Added

- Open My Tool from the Unity Tools menu.
```

リリース作成とサイト更新を許可し、コミットに `1.0.0` タグを付けてプッシュします。`v` は付けません。**Releases** の 4 ファイルとリリースノート、**Actions → Build VPM listing** の結果を確認します。

`https://alice.github.io/MyTool/` と `https://alice.github.io/MyTool/index.json` を開きます。サイトだけが失敗した場合はタグを動かさず、修正後に既定のブランチでサイトのワークフローを再実行します。

---

[ガイド一覧](README.md) · [English](../en-US/package.md) · [한국어](../ko-KR/package.md) · [繁體中文](../zh-TW/package.md) · [简体中文](../zh-CN/package.md)
