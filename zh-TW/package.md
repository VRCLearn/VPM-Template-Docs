# 發佈第一個 Unity 套件

以 `Alice/MyTool` 為例，完成後使用者可以透過一個網站新增 VPM 清單，也可以從 GitHub Release 下載手動匯入套件。已有公開 ZIP 時可以直接[建立清單](listing.md)。

## 建立專案

1. 打開 [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package)，選擇 **Use this template → Create a new repository**，建立公開存放庫。複製後用 Unity Hub 打開存放庫根目錄。範例使用 Unity 2022.3.22f1。
2. 在 Unity 選擇 **Tools → VRCLearn → Package Example**，確認可以顯示版本，然後關閉 Unity。
3. 將 `Packages/com.vrclearn.example` 改名為 `Packages/com.alice.mytool`，將其中 `package.json` 的 `name` 改為 `com.alice.mytool`。發佈後保持這個 ID 穩定。
4. 對照[欄位參考](fields.md)取代名稱、簡介、作者、公開電子郵件信箱、網址、版本、關鍵字和授權條款。逐項更新或刪除 `localizations`，包括 `en-US`。按需聲明 `vpmDependencies`。
5. 用自己的指令碼、組件和命名空間取代範例。新專案應由 Unity 為新資源產生獨立的 GUID，提交對應的 `.meta` 檔案。遷入已有套件時保留原資源 GUID。
6. 重新打開專案，檢查 Console、組件和 `Packages/packages-lock.json`。更新 README、授權條款檔案及 `CHANGELOG.md`，將變更提交到預設分支。

重新命名套件時，請一併替換 `Packages/.gitignore` 與 `.github/workflows/release-package.yml` 的 `package` 參數中的 `com.vrclearn.example`。前者讓 Git 納入套件原始碼，後者指定要發布的套件。

省略 `package` 參數時，`Packages/` 下必須剛好有一個候選套件。在 Git 儲存庫中，建置工具會排除已忽略且未追蹤的相依套件。詳見[工作流程參數](workflows.md)。

## 開發專案的 VPM 相依套件

提交 `Packages/vpm-manifest.json`，讓協作者取得開發專案的相依套件清單和鎖定版本。下載的套件目錄無須提交。使用者安裝套件時需要的相依套件，請在套件內 `package.json` 的 `vpmDependencies` 中宣告。

## 設定網站

修改根目錄 `source.json` 中的清單身份、作者和公開索引網址，將 `githubRepos` 設為 `["Alice/MyTool"]`。參考[最小設定](listing.md)取代或刪除範例圖片、翻譯與 `infoLink`。這三項不會根據存放庫名自動更新。

在 **Settings → Pages → Build and deployment → Source** 選擇 **GitHub Actions**。只發佈套件時可以移除根目錄 `source.json` 並跳過 Pages 設定。這樣會停止後續建立網站，已部署的頁面仍保留。

## 預覽附件

打開 **Actions → Build and publish a VPM package → Run workflow**。手動執行只會產生和驗證附件。下載工作流程成品，解壓後檢查以下四個檔案。

| 檔案 | 檢查內容 |
| --- | --- |
| `com.alice.mytool-1.0.0.zip` | 根目錄包含套件資訊清單，封存檔不超過 64 MiB |
| `com.alice.mytool-1.0.0.unitypackage` | 作者 Alice、顯示名稱 My Tool 對應 `Assets/Alice/My Tool/` |
| `package.json` | 與 ZIP 內的資訊清單逐位元組一致，不超過 1 MiB |
| `SHA256SUMS.txt` | 其他三個檔案的 SHA-256 摘要 |

建置工具會補入套件目錄缺少的根目錄說明、變更紀錄和授權檔案。隱藏檔案及 `node_modules` 不封裝，`Samples~` 等目錄只留在 ZIP 中。不要把私有檔案放入套件目錄。同一個 Unity 專案只選一種安裝方式，手動匯入不會自動安裝 VPM 相依套件。

## 發佈和驗證

將套件版本設為 `1.0.0`，在變更紀錄裡寫入唯一的對應項目，取代範例日期和內容。

```markdown
## [1.0.0] - 2026-12-18

### Added

- Open My Tool from the Unity Tools menu.
```

提交後在該提交上建立並推送同名穩定版本標籤 `1.0.0`，不加 `v`。確認存放庫允許工作流程建立 Release 和觸發清單工作流程。檢查 **Releases** 的四個附件與版本資訊，再查看 **Actions → Build VPM listing**。

開啟 `https://alice.github.io/MyTool/` 和 `https://alice.github.io/MyTool/index.json`。如果只有網站部署失敗，修復後從預設分支重跑清單工作流程，保留原發佈標籤。

---

[文件目錄](README.md) · [English](../en-US/package.md) · [日本語](../ja-JP/package.md) · [한국어](../ko-KR/package.md) · [简体中文](../zh-CN/package.md)
