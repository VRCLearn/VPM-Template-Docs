# 為已有存放庫新增清單

只想匯總已有公開套件時，按[清單指南](listing.md)另建存放庫，在 `githubRepos` 中填寫現有來源。保留原有標籤、附件和發佈流程。

## 保留原有 Pages 網址

1. 先儲存線上索引，記錄清單的 `id`、`url`、套件 ID、版本、下載網址和摘要。檢查現有 Pages 是否還承載其他網頁。部署會取代該網址的現有網站。
2. 準備[清單工作流程](https://github.com/VRCLearn/Template-VPM-Listing/blob/main/.github/workflows/build-listing.yml)及根目錄的 `source.json`。保留公開 ID 和網址，按原有來源重建設定。注意產生索引的版本對應關係與輸入設定的來源陣列結構不同。
3. 將本機圖片整理到 `website/`，更新引用，核對深淺主題、頁頭連結和翻譯。準備切換時在 **Settings → Pages** 選擇 **GitHub Actions**。
4. 切換前先按 [Builder 本機驗證指南](https://github.com/VRCLearn/VPM-Builder-Action/blob/main/docs/development.md)試建置，比較所有版本和下載目標。解決差異，避免兩個工作流程同時部署到同一網站。
5. 從預設分支執行 **Build VPM listing**，打開原有完整索引網址及單一套件索引，抽查 ZIP 摘要。保留歷史發佈和標籤。

## 保留自訂封裝

僅建清單時，已有公開 ZIP 在根目錄包含套件資訊清單即可。需要重複使用發佈流程時，在同次執行的前置作業產生[四個附件](workflows.md#發佈自訂成品)，先手動驗證再推送新版本標籤。

從存放庫根目錄遷到 `Packages/<套件 ID>/` 會改變 UPM 的 Git 安裝網址，遷移前核對安裝說明。繼續使用根目錄套件時可顯式設定 `package: .`。

---

[文件目錄](README.md) · [English](../en-US/migration.md) · [日本語](../ja-JP/migration.md) · [한국어](../ko-KR/migration.md) · [简体中文](../zh-CN/migration.md)
