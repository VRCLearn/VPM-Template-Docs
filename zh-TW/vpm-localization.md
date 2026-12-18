# VRCLearn 在地化擴充

清單維護者為清單提供翻譯，套件作者為各版本提供翻譯。所有語言共用一份索引。其他欄位見[欄位參考](fields.md)。

## 填寫翻譯

根目錄 `source.json` 中可以只翻譯清單簡介。下例展示相關欄位。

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

套件 `package.json` 中透過 `displayName` 翻譯顯示名稱。保持 `name` 作為穩定套件 ID。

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

每個語言項目至少包含一個允許的非空字串欄位。沒有翻譯時省略欄位或整個 `localizations`。語言標籤采用包含語言和地區的 BCP 47 形式，如 `zh-CN`、`ja-JP`、`en-US`。僅寫 `en` 或 `zh-Hant` 缺少地區。鍵名忽略大小寫，不能同時使用 `en-US` 和 `en-us`。重複鍵、無效標籤和不支援的欄位會導致產生失敗。

## 選擇顯示文字

每個欄位分別比對。先忽略大小寫查詢完整標籤，再查詢僅地區不同的項目。後者按完整標籤的 ASCII 小寫形式排序，使用第一個提供該欄位的項目。文字系統等其他子標籤仍要一致。最後使用預設欄位。沒有套件顯示名稱時顯示套件 ID，沒有簡介時省略簡介。

例如，`en-GB` 可以使用該地區的名稱和 `en-US` 的簡介。`zh-Hant-TW` 可以使用 `zh-Hant-HK` 的缺失欄位。

## 讓變更生效

清單翻譯位於索引頂層，修改後重新建置網站。套件翻譯來自對應發佈版本的資訊清單，修正後發佈新版本並重新整理索引。若匯入其他 VPM 清單，則保留來源資訊清單。只改存放庫裡的套件資訊清單不會改變已發佈版本。

---

[文件目錄](README.md) · [English](../en-US/vpm-localization.md) · [日本語](../ja-JP/vpm-localization.md) · [한국어](../ko-KR/vpm-localization.md) · [简体中文](../zh-CN/vpm-localization.md)
