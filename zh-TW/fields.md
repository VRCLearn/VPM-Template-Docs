# 套件和清單欄位參考

以下必填項以 VRCLearn 範本和內建工作流程為準。使用其他發佈工具時，欄位要求可能不同。首次套用範本時，建議在兩個 JSON 檔案中搜索 `vrclearn`，忽略大小寫，逐項檢查作者、翻譯和連結。

## package.json

預設位置為 `Packages/<套件 ID>/package.json`。這裡的欄位描述一個版本的套件。[發佈指南](package.md)中的最小範例如下。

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

### 發佈必填項

| 欄位 | 類型 | 用途 |
| --- | --- | --- |
| `name` | 字串 | 穩定的套件 ID。至少兩段，以點分隔。每段以小寫字母或數字開頭，後續可包含連字號和底線。用於相依套件宣告和附件命名。 |
| `version` | 字串 | 穩定版 `X.Y.Z`，多位數字不以零開頭。須與新標籤及變更紀錄一致。 |
| `displayName` | 字串 | 預設顯示名稱，兼作手動匯入的末級目錄。 |
| `author` | 物件 | 套件作者，包含以下兩個必填欄位。 |
| `author.name` | 字串 | 作者名，兼作手動匯入的上級目錄。 |
| `author.email` | 必填字串 | 套件作者的聯絡信箱，會隨套件資訊清單公開。 |

透過 Unity 手動匯入 `.unitypackage` 檔案時，預設路徑為 `Assets/<author.name>/<displayName>/`。作者名和顯示名稱都必須是有效的單一資料夾名。名稱中間的空格會保留，翻譯不會改變路徑。

### 可選項

| 欄位 | 類型 | 用途 |
| --- | --- | --- |
| `unity` | 字串 | 最低 Unity 主要與次要版本，如 `2022.3`。 |
| `description` | 字串 | 預設套件簡介。 |
| `author.url` | 網址 | 套件作者首頁。 |
| `license` | 字串 | 套件的授權條款表達式，同時提供對應的授權檔案。 |
| `keywords` | 字串陣列 | 描述套件的關鍵字。 |
| `dependencies` | 物件 | Unity Package Manager 相依套件，以套件 ID 為鍵。 |
| `vpmDependencies` | 物件 | VPM 套件 ID 到版本要求的對應關係，如 `{"nadena.dev.ndmf":">=1.0.0"}`。收錄來源還要設定 `vpmRepos`。 |
| `localizations` | 物件 | VRCLearn 擴充。按語言地區覆蓋顯示名稱和簡介。 |
| `documentationUrl` | 網址 | 文件連結，預設指向存放庫 README。 |
| `changelogUrl` | 網址 | 變更紀錄連結，預設指向該版本的 GitHub Release。 |
| `licensesUrl` | 網址 | 授權連結。封裝的 `LICENSE` 與存放庫根目錄檔案一致時，預設指向該標籤的根目錄授權檔案。注意複數拼寫。 否則，若套件內的 README.md 與根目錄檔案一致且含有 `## License` 標題，則連結至對應標籤下的該章節。 |

### 自動產生項

| 欄位 | 產生規則 |
| --- | --- |
| `url` | 建置工具寫入該 Release 的 ZIP 直接下載連結，覆蓋輸入值。 |
| `repository.type`、`repository.url`、`repository.revision` | 建置時傳入提交雜湊值後，重寫來源物件，包含 Git 類型、複製網址與完整提交雜湊值。 |
| `sourceRevision` | 對應原始碼提交雜湊值。外部成品如含此欄位，須與工作流程檢出的提交一致。 |
| `zipSHA256` | 清單記錄的 ZIP 摘要。源資訊清單含此欄位會導致封裝失敗。外部 VPM 索引保留上游記錄。 |

## source.json

兩個範本都從存放庫根目錄讀取。缺少此檔案時跳過網站建置，存在卻無效時建置失敗。[清單指南](listing.md)提供可用的最小設定。

### 清單身份

| 欄位 | 類型 | 用途 |
| --- | --- | --- |
| `name` | 必填字串 | 預設清單名稱。 |
| `id` | 必填字串 | 清單的穩定身份。修改後派生的單一套件清單 ID 也會改變。 |
| `url` | 必填 HTTPS 網址 | 完整的公開 `index.json` 網址，用於複製與新增清單。 |
| `author` | 必填物件 | 清單維護者，與套件作者分開設定。 |
| `author.name` | 必填字串 | 清單維護者名稱，輸出為索引中的 `author` 字串。 |
| `author.url` | HTTPS 網址 | 維護者首頁，輸出為索引中的 `authorUrl`。 |
| `author.email` | 選填字串 | 清單維護者的公開聯絡信箱。 |
| `description` | 字串 | 預設清單簡介。 |
| `localizations` | 物件 | VRCLearn 擴充。按語言地區覆蓋標題和簡介。 |

### 套件來源

至少設定一種來源。多個來源可組合使用。

| 欄位 | 類型 | 用途 |
| --- | --- | --- |
| `githubRepos` | 陣列 | 每項為 `Owner/Repo` 字串，或同時包含以下兩項的篩選物件。 |
| `githubRepos[].repo` | 字串 | GitHub 存放庫名，包含所有者。 |
| `githubRepos[].packages` | 字串陣列 | 只收錄這些套件 ID，不能為空。 |
| `packages` | 物件陣列 | 直接指定 ZIP 來源，每項須含以下兩項。 |
| `packages[].name` | 字串 | ZIP 內資訊清單應符合的套件 ID。 |
| `packages[].releases` | 網址陣列 | 非空的 HTTPS 下載直接下載連結清單，每個版本對應一個 ZIP。 |
| `vpmRepos` | 物件陣列 | 外部索引來源，每項須含以下兩項。 |
| `vpmRepos[].url` | HTTPS 網址 | 上游 VPM 索引網址。 |
| `vpmRepos[].packages` | 字串陣列 | 明確指定收錄的套件 ID，不能為空，不自動引入相依套件。 |
| `stableOnly` | 布林值 | 預設 `false`。開啟後跳過 GitHub 標記的預發佈，並過濾所有來源中的預發佈版本。 |

### 網站與連結

以下均為可選項。保留頁頭按鈕時使用下面的片段。

```json
{
    "infoLink": {
        "url": "https://github.com/Alice/MyTool",
        "text": "Source and documentation"
    }
}
```

| 欄位 | 類型 | 用途 |
| --- | --- | --- |
| `infoLink` | 物件 | 頁頭資訊按鈕。刪除整個物件即可隱藏。更換套件來源或作者網址不會改變按鈕目標。 |
| `infoLink.url` | HTTPS 網址 | GitHub 域名使用 GitHub 圖示，其他域名使用網站圖示。 |
| `infoLink.text` | 字串 | 停留提示和無障礙標籤。只有網址時按鈕隱藏。內建文案 `Source and documentation` 支援介面翻譯。 |
| `bannerUrl` | 字串 | 預設橫幅，展示區域比例為 5∶1。 |
| `bannerDarkUrl` | 字串 | 深色橫幅，相依套件預設橫幅。 |
| `faviconUrl` | 字串 | 預設網站圖示。 |
| `faviconDarkUrl` | 字串 | 深色網站圖示，相依套件預設圖示。 |
| `theme` | 物件 | Material 3 深淺主題設定。 省略或填入 `{}` 時使用 `#6CB6FF` 和 `vibrant`。 |
| `theme.color` | 字串 | 主題物件非空時必填。使用六位十六進位種子色（`#RRGGBB`）。 |
| `theme.variant` | 字串 | 配色方案，預設 `tonal-spot`。詳見[網站外觀](listing.md#外觀)。 |

<a id="theme-variants"></a>

### 網站配色方案

VPM 建置工具接受以下 9 個 `theme.variant` 值。

`tonal-spot`, `fidelity`, `monochrome`, `neutral`, `vibrant`, `expressive`, `content`, `rainbow`, `fruit-salad`

Package Maker 1.0.0 預設寫入 `tonal-spot`，選擇 Vibrant 時寫入 `vibrant`。若要使用其他方案，可修改 `source.json` 的 `theme` 物件。下例在網站套用 `expressive`，既有的 README 按鈕 SVG 不會自動更新。

```json
{
    "theme": {
        "color": "#6CB6FF",
        "variant": "expressive"
    }
}
```

### 翻譯覆蓋

| 位置 | 欄位 | 覆蓋內容 |
| --- | --- | --- |
| `package.json` | `localizations.zh-CN.displayName` | 套件顯示名稱 |
| `package.json` | `localizations.zh-CN.description` | 套件簡介 |
| `source.json` | `localizations.zh-CN.name` | 清單標題 |
| `source.json` | `localizations.zh-CN.description` | 清單簡介 |

只改預設欄位時，原來的翻譯仍可覆蓋新名稱。詳見[在地化擴充](vpm-localization.md)。

## 產生的索引

完整清單位於 `index.json`，所有來源合並後的記錄位於 `packages.<套件 ID>.versions.<版本>`。注意，輸入的 `packages` 是直接下載連結設定陣列，輸出的同名欄位是對應關係。每個 `<套件 ID>/index.json` 具有派生的獨立 ID 和網址，僅包含該套件的各版本。

---

[文件目錄](README.md) · [English](../en-US/fields.md) · [日本語](../ja-JP/fields.md) · [한국어](../ko-KR/fields.md) · [简体中文](../zh-CN/fields.md)
