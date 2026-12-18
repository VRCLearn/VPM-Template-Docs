# 工作流程參考

兩個範本都使用 [VPM-Builder-Action](https://github.com/VRCLearn/VPM-Builder-Action) 的可重複使用工作流程。在作業層級透過 `uses` 引用。Builder 使用工作流程所在存放庫及對應提交檢出對應的程式碼。

## build-listing.yml

只從呼叫方的預設分支產生網站。先在 GitHub Pages 中選擇 GitHub Actions。建置階段只需要 `contents: read`，輸出 `ready`、`artifact_name` 和 `artifact_id`。範本中的部署作業持有 `actions: read`、`pages: write`、`id-token: write`，會核驗目前工作流程執行內的成品名稱和 ID。

| 輸入 | 預設值 | 用途 |
| --- | --- | --- |
| `index-script` | 內建建置工具 | 存放庫內的自訂 Python 指令碼，接收 `--output PATH` 和唯讀 GitHub 權杖。只執行可信指令碼。 |
| `config-flag` | 省略 | 傳入設定路徑的參數，如 `--config`。 |
| `indent` | `4` | 自訂指令碼產生的索引完成在地化後的 JSON 縮排。 |

根目錄中的 `source.json` 控制網站建置。首次發佈前可能跳過部署，詳見[常見問題](faq.md)。範本在發佈事件或預設分支的清單設定、圖片及清單工作流程變化後重新整理。每日檢查產生內容與線上 `site.sha256`，內容一致時跳過部署。手動執行會重新部署已就緒的網站。設定存放庫變數 `VPM_SCHEDULED_REFRESH=false` 可關閉排程檢查。

若其他發佈流程使用 `GITHUB_TOKEN`，通常需要從預設分支顯式觸發清單建置。觸發作業需要 `actions: write`。套件範本已包含此步驟。

## release-package.yml

手動執行用於驗證套件。新建並推送與版本相符的穩定版標籤才會發佈。建置作業唯讀，發佈需要 `contents: write`。發佈後要重新整理網站時再授予 `actions: write`。

| 輸入 | 預設值 | 用途 |
| --- | --- | --- |
| `package` | 自動發現 | 指定套件目錄，例如 `Packages/com.alice.mytool`。位於根目錄的套件使用 `.`，成品須輸出到檢出目錄之外。 |
| `unity-root` | `Assets/<author.name>/<displayName>` | 手動匯入位置。 |
| `root-guid` | 自動產生 | 手動匯入根目錄的 GUID。 |
| `refresh-listing` | `false` | 有網站設定時檢查 ZIP 能否建立索引，發佈成功後觸發清單工作流程。 |
| `artifact-name` | 省略 | 選用同次執行中其他作業上傳的成品，跳過封裝。不可與前面三個路徑和 GUID 參數一起設定。 |

## 發佈自訂成品

在同一次執行的 `build` 作業中用 `actions/upload-artifact` 上傳 `release-assets/`，命名為 `custom-release`。在 `jobs` 下增加以下作業，將占位符換成已審查的完整提交雜湊值。

```yaml
    release:
        needs: build
        permissions:
            contents: write
        uses: VRCLearn/VPM-Builder-Action/.github/workflows/release-package.yml@<full-commit-sha>
        with:
            artifact-name: custom-release
```

成品根目錄只放[四個發佈檔案](package.md)。將 `name` 和 `version` 設為資訊清單中的對應值，在該目錄按下列順序產生摘要檔案。

```sh
sha256sum "$name-$version.zip" "$name-$version.unitypackage" package.json > SHA256SUMS.txt
```

ZIP 根目錄要包含與獨立資訊清單逐位元組一致的 `package.json` 和含對應版本說明的 `CHANGELOG.md`。資訊清單中的 `url` 為 `https://github.com/OWNER/REPO/releases/download/VERSION/NAME-VERSION.zip`。如含 `sourceRevision`，它須與目前檢出的提交一致。

UnityPackage 的 gzip 檔案名必須為 `archtemp.tar`，每項 GUID 記錄需要 `pathname` 和 `asset.meta`。自訂建置者負責確認匯入內容。發佈前會重新下載附件並與驗證作業的摘要核對。

## 更新策略

公開範本的網站建置預設跟隨 Builder 的 `main`，套件建置和發佈固定到已審查的 40 位提交雜湊值。更換固定提交雜湊值前先審查變更並手動試執行。網站建置工具更新不會改寫範本存放庫中的工作流程檔案。若長期沒有存放庫活動，檢查 GitHub Actions 中的排程工作流程是否仍啟用。

---

[文件目錄](README.md) · [English](../en-US/workflows.md) · [日本語](../ja-JP/workflows.md) · [한국어](../ko-KR/workflows.md) · [简体中文](../zh-CN/workflows.md)
