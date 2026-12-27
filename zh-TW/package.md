# 發佈第一個 Unity 套件

以 `Alice/MyTool` 為例，完成後使用者可以透過一個網站新增 VPM 清單，也可以從 GitHub Release 下載手動匯入套件。已有公開 ZIP 時可以直接[建立清單](listing.md)。

## 建立專案

1. 打開 [Template-VPM-Package](https://github.com/VRCLearn/Template-VPM-Package)，選擇 **Use this template → Create a new repository**，建立公開存放庫。複製後用 Unity Hub 打開存放庫根目錄。範本使用 Unity 2022.3.22f1。
2. 開啟 **Tools → VRCLearn → Package Maker**。以套件 ID `com.alice.mytool` 和版本 `1.0.0` 為例，填寫顯示名稱、簡介、作者及公開電子郵件地址。發佈後請保持套件 ID 不變。

### Package Maker

Package Maker 預設使用系統語言。你可以在視窗右上角的選單中切換語言，下次開啟時會沿用你的選擇。

- **建立套件** — 可選擇 Editor、Runtime 或兩者。如需組件定義，請勾選 **產生組件定義**。
- **轉換資源** — 選擇已匯入的 `Assets/` 子資料夾。工具會連同 `.meta` 移動資源，並分離 Editor 與執行階段內容。已有 `.asmdef` 或 `.asmref` 時請關閉 **產生組件定義**。若資料夾包含 C# 指令碼，移動後請等待 Unity 重新編譯完成。檢查程式碼中的固定路徑與組件參照。

1. 在範本副本中勾選 **初始化儲存庫**，填寫 `Alice/MyTool` 和主題色（例如 `#6CB6FF`）。若只想建立套件並保留現有儲存庫設定，請取消勾選。
2. 在 **配色方案** 中選擇 9 種方案之一，預設使用 **Tonal Spot**（調性點綴）。請參閱[完整方案清單](fields.md#theme-variants)。
3. **檢查變更** — 核對移動和取代清單。初始化會更新 Git 忽略規則及發佈目標，寫入 `source.json`，重新建立變更紀錄與五種語言的 README 和指南架構。請先儲存需要保留的內容。工具不會備份，操作無法復原。

    勾選初始化儲存庫後，請在預覽中核對 `ProjectSettings/ProjectSettings.asset` 的變更。工具只會更新仍使用範本預設值的欄位，保留自訂值。

    - 公司名稱取自作者，產品名稱取自顯示名稱。
    - Windows 套件名稱取自套件 ID，將 `_` 替換為 `-` 後最多取前 50 個字元。Windows 應用程式說明使用套件簡介，若簡介空白則使用顯示名稱。

4. **套用變更** — 等 Unity 註冊新套件並編譯成功。按下 **完成並移除 Package Maker** 後，工具會等 Unity 重新編譯完成，再永久刪除整個內嵌工具資料夾，包括本機修改。若要保留工具，可在套用前取消勾選 **設定完成後移除 Package Maker**，或直接關閉結果視窗。

### 檢查產生的 README

五種語言的 README 都有版本徽章與三個按鈕。**VPM** 開啟套件網站，**UnityPackage** 開啟最新發行版本，**Git** 跳至 Unity 安裝說明與套件的 Git 網址。首次公開發佈後，請檢查徽章與下載連結。

初始化時，工具會將淺色與深色模式的配色寫入 `docs/assets/buttons/<locale>/` 下的 SVG。請將這些檔案提交至 Git。移除工具後仍會保留這些檔案。日後變更 `source.json` 的主題時，如要讓按鈕與網站保持一致，請另外更新 SVG。

### README 版面配置與圖片

初始化儲存庫時，**README 版面配置**預設為**標題＋橫幅**，套件名稱顯示在橫幅上方。選擇**僅標題**可隱藏橫幅。若圖片已包含套件名稱，可選擇**僅橫幅**。

初始化前可視需要加入圖片。共用的 84 像素圖示放在 `docs/assets/icon.svg` 或 `docs/assets/icon.png`，各語言的全寬橫幅放在 `docs/assets/banners/<locale>.svg` 或 `docs/assets/banners/<locale>.png`。兩種格式並存時優先使用 SVG。操作示範圖放在 `docs/assets/demos/<locale>/demo.svg`。請將 `<locale>` 換成 `zh-TW` 等語言代碼。缺少橫幅的語言會顯示套件名稱，缺少圖示或示範圖時則省略該圖片。

英文首頁為 `README.md`，其餘四種語言使用 `docs/README.<locale>.md`。各首頁分別連到對應的 `docs/guide.<locale>.md` 及其中的 `#installation` 章節。翻譯章節標題時請保留安裝錨點。

Package Maker 會在初始化時檢查圖片。現有儲存庫可直接編輯圖片連結。例如，英文首頁引用 `docs/assets/banners/en-US.svg`，繁體中文首頁引用 `assets/banners/zh-TW.svg`。請一併提交圖片與引用圖片的文件，並保留原有的套件 ID、Unity GUID、發行紀錄和目錄來源設定。

### 手動設定現有套件

略過初始化時，將自己的套件放入 `Packages/com.alice.mytool/`，把套件資訊清單的 `name` 設為 `com.alice.mytool`。保留原有 GUID，工具與自己的套件分開存放。

將範本 `Packages/.gitignore` 的套件規則改為 `!/com.alice.mytool/`，再將 `.github/workflows/release-package.yml` 的 `package` 設為 `Packages/com.alice.mytool`。

省略 `package` 參數時，`Packages/` 下必須剛好有一個候選套件。在 Git 儲存庫中，建置工具會排除已忽略且未追蹤的相依套件。詳見[工作流程參數](workflows.md)。

### 預覽前檢查

無論採用哪種方式，預覽前請核對[套件欄位](fields.md)、相依套件、翻譯、授權及發行說明。手動匯入路徑為 `Assets/<author.name>/<displayName>`，請使用有效的資料夾名稱。檢查 Console，提交套件原始碼、`.meta`、更新後的鎖定檔和儲存庫變更，再推送分支進行預覽。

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
