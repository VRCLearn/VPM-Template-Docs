# 常見問題

## 工作流程透過了，為什麼沒有網站？

查看建置摘要。缺少根目錄 `source.json` 時會跳過建立網站。如果來源只有尚未公開發佈的 GitHub 存放庫，也可能跳過部署。無效設定則會報錯。核對[清單欄位](fields.md#sourcejson)，從預設分支重跑 **Build VPM listing**。

## 為什麼還顯示範例名稱，或者開啟了範本存放庫？

檢查兩個 JSON 檔案中的 `localizations`，包括 `en-US`。套件名稱對應 `displayName`，清單標題對應 `name`。另外取代 `infoLink.url`，提供 `infoLink.text` 才會顯示按鈕。不需要按鈕時刪除整個物件。

修改清單翻譯後重新整理網站。套件翻譯要檢查已發佈的實際資訊清單，修正後發佈新版本。詳見[在地化擴充](vpm-localization.md)。

## 手動執行只得到了附件，為什麼沒發佈？

手動執行用於驗證。確認新標籤如 `1.0.0` 與資訊清單和帶日期的變更紀錄項目完全一致，參見[發佈指南](package.md)。如果只有部署失敗，保留原標籤並重跑清單工作流程。

## 為什麼缺少手動下載或相依套件？

只有 ZIP 的套件也能收錄。若要提供手動匯入，請在同一 GitHub Release 附加同名的 `.unitypackage`。單一套件按鈕只新增該套件的索引。檢查 `vpmDependencies`，確認每個相依套件都有可用來源，按需[收錄外部套件](listing.md#選擇來源)。

---

[文件目錄](README.md) · [English](../en-US/faq.md) · [日本語](../ja-JP/faq.md) · [한국어](../ko-KR/faq.md) · [简体中文](../zh-CN/faq.md)
