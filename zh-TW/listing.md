# 建立套件清單

如果已有公開套件，可用 [Template-VPM-Listing](https://github.com/VRCLearn/Template-VPM-Listing) 獨立建立網站。新套件與網站放在一起時使用[套件範本](package.md)，兩者讀取同一套 `source.json` 設定。

## 建立存放庫

選擇 **Use this template → Create a new repository**。以下範例的清單存放庫是 `Alice/Catalog`，已有發佈的套件存放庫是 `Alice/MyTool`。在新存放庫的 **Settings → Pages → Build and deployment → Source** 選擇 **GitHub Actions**。

## 最小設定

將根目錄的 `source.json` 取代為自己的設定。清單 ID 應獨立於套件 ID，網址要保留存放庫名的大小寫。

```json
{
    "name": "Alice's Tools",
    "id": "com.alice.catalog",
    "author": { "name": "Alice" },
    "url": "https://alice.github.io/Catalog/index.json",
    "githubRepos": ["Alice/MyTool"]
}
```

上例省略了頁頭按鈕。保留按鈕時請同時修改 `infoLink.url` 和 `infoLink.text`。修改 `githubRepos` 不會更新它。檢查清單翻譯和圖片，詳見[欄位參考](fields.md)。

## 選擇來源

可以組合以下來源。即使清單和套件在同一存放庫，也要明確列出自己的存放庫。

- **GitHub Release** 使用 `githubRepos`。預設跳過草稿，優先讀取獨立資訊清單和 GitHub 提供的 ZIP 摘要。缺少獨立資訊清單時讀取 ZIP，缺少摘要時下載 ZIP 計算。無效的獨立資訊清單會使建置失敗。套件版本取自資訊清單。只收錄指定套件時使用 `{"repo":"Alice/MyTool","packages":["com.alice.mytool"]}`。
- **直接下載** 使用下方的 `packages`。每個 ZIP 的根目錄資訊清單必須與指定套件名稱一致。將此片段合並到最小設定，刪除不用的來源。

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

- **外部 VPM 索引** 使用 `vpmRepos`。例如為自己的工具收錄 NDMF，保留自己的來源並加入下方的外部來源。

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

建置工具從不超過 16 MiB 的外部索引複製指定套件的版本記錄，沿用原下載網址，不重新驗證上游 ZIP。僅選擇可信來源。缺少指定套件或同一套件同一版本的資訊清單衝突時建置失敗。預設包含預發佈版，按需設定 `stableOnly` 為 `true`。

在自己套件的 `vpmDependencies` 聲明所需版本。清單不會自動加入間接相依套件。若使用者沒有其他來源，按需逐項收錄。

## 外觀

在 `source.json` 中省略 `theme` 或填入 `{}` 時，網站使用 `#6CB6FF` 和 `vibrant`。設定 `theme.color` 後，預設採用調性點綴（`tonal-spot`）產生深淺兩套顏色。只填寫 `theme.variant` 會使建置失敗。

```json
{
    "theme": {
        "color": "#5F8A62"
    }
}
```

可選方案有 `vibrant`、`tonal-spot`、`fidelity`、`monochrome`、`neutral`、`expressive`、`content`、`rainbow`、`fruit-salad`。

```json
{
    "bannerUrl": "website/banner.png",
    "bannerDarkUrl": "website/banner-dark.png",
    "faviconUrl": "website/favicon.png",
    "faviconDarkUrl": "website/favicon-dark.png"
}
```

圖片可用相對於設定檔案的路徑或 HTTP(S) 網址。本機圖片每個最多 8 MiB。橫幅支援 AVIF、GIF、JPEG、PNG、WebP，圖示支援 ICO、PNG。將圖片放在 `website/`，與 Unity 的 `Assets/` 隔離。深色圖必須搭配預設圖，只有預設圖時兩種模式共用。

## 驗收

提交到預設分支，檢查 **Actions → Build VPM listing**。需要立即重新整理時，選擇預設分支手動執行。打開以下三個網址核對結果。

| 網址 | 預期 |
| --- | --- |
| `https://alice.github.io/Catalog/` | 優先展示最新穩定版，沒有穩定版時展示最高預發佈版 |
| `https://alice.github.io/Catalog/index.json` | 頂部按鈕新增的完整清單 |
| `https://alice.github.io/Catalog/com.alice.mytool/index.json` | 僅收錄指定套件的獨立清單 |

網站每天檢查變化，內容未變時跳過部署。詳見[工作流程](workflows.md)和[遷移指南](migration.md)。

---

[文件目錄](README.md) · [English](../en-US/listing.md) · [日本語](../ja-JP/listing.md) · [한국어](../ko-KR/listing.md) · [简体中文](../zh-CN/listing.md)
