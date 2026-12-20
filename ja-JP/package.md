# Unity パッケージを公開する

ここでは `Alice/MyTool` を例に、パッケージと配布サイトを同じリポジトリで管理します。すでに ZIP を公開している場合は[カタログだけを作成](listing.md)できます。

## プロジェクトの準備

1. [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package) で **Use this template → Create a new repository** を選び、公開リポジトリを作成します。クローンして Unity Hub でルートを開きます。テンプレートの Unity バージョンは 2022.3.22f1 です。
2. **Tools → VRCLearn → Package Maker** を開きます。ここではパッケージ ID を `com.alice.mytool`、バージョンを `1.0.0` とし、表示名、説明、作者、公開用メールアドレスを入力します。公開後は ID を変更しないでください。

### Package Maker

- **Create package** — 新規作成では Editor と Runtime の一方または両方を選びます。**Generate asmdefs** を有効にするとアセンブリ定義を生成します。
- **Convert assets** — インポート済みの `Assets/` 配下のフォルダーを選びます。ツールは `.meta` と一緒にアセットを移動し、Editor 用とランタイム用に分けます。`.asmdef` や `.asmref` がある場合は **Generate asmdefs** をオフにします。移動後に固定パスとアセンブリ参照を確認してください。

1. テンプレートのコピーで **Initialize repository** を有効にし、`Alice/MyTool` とテーマカラー（例 `#6CB6FF`）を入力します。リポジトリ設定を変えずパッケージだけを作る場合はオフにします。
2. Package Maker 1.0.0 の **Theme scheme** では **Tonal Spot**（既定）または **Vibrant** を選べます。初期化後に `source.json` の `theme.variant` を編集すると、[サイト用の全 9 種類の配色](fields.md#theme-variants)から選べます。
3. **Review changes** — 移動と上書きの一覧を確認します。初期化すると Git の除外設定と公開対象が変わり、`source.json`、変更履歴、5 言語の README とガイドのひな形が書き込まれます。バックアップも取り消し機能もないため、必要な内容は先に保存してください。
4. **Apply changes** — Unity が新しいパッケージを登録し、コンパイルが成功するまで待ちます。**Finish and remove Package Maker** を押すと、ローカルの変更も含めツールのフォルダー全体が削除されます。残す場合は適用前に **Remove Package Maker after setup** をオフにするか、結果画面を閉じます。

### 生成された README の確認

5 言語の README にはバージョンバッジと 3 つのボタンが付きます。**VPM** は配布サイト、**UnityPackage** は最新のリリース、**Git** は Unity でのインストール手順とパッケージの Git URL に移動します。初回リリースの公開後にバッジとダウンロードリンクを確認してください。

初期化時にライト・ダーク両対応のボタン SVG が `docs/assets/buttons/<locale>/` に生成されます。Git に追加してください。ツールを削除しても SVG は残ります。後から `source.json` の配色を変更した場合は、サイトに合わせて SVG も別途更新してください。

### 既存パッケージを手動で設定する

初期化を省く場合はツールとは別に `Packages/com.alice.mytool/` を用意し、マニフェストの `name` を `com.alice.mytool` にします。既存の GUID は維持してください。

テンプレートの `Packages/.gitignore` の対象を `!/com.alice.mytool/` に変更し、`.github/workflows/release-package.yml` の `package` を `Packages/com.alice.mytool` に設定します。

`package` を省略する場合、`Packages/` 内の候補は 1 つに限ります。Git リポジトリでは無視対象の未追跡の依存パッケージを除外します。[ワークフロー](workflows.md)も参照してください。

### プレビュー前の確認

どちらの方法でも、プレビュー前に[マニフェストの項目](fields.md)、依存関係、翻訳、ライセンス、リリースノートを確認します。手動インポート先の `Assets/<author.name>/<displayName>` には有効なフォルダー名を使います。Console を確認し、ソース、`.meta`、更新したロックファイルと設定をコミットしてブランチをプッシュします。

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
