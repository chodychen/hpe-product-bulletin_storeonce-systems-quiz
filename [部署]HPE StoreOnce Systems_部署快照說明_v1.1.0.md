# [部署]HPE StoreOnce Systems 部署快照說明

## 0) 版本說明

- 版本代碼：v1.1.0。
- 更新日期：2026/07/17。
- 功能說明：記錄 HPE StoreOnce Systems 學員測驗的本機部署快照內容與發布前檢查結果。

## 1) 快照內容

- 1) 入口檔：`index.html`，與正式學員測驗 `[正式][UT專題] HPE Product Bulletin StoreOnce Systems 查規格小遊戲_v1.1.0.html` 的 SHA-256 必須一致。
- 2) 題庫：60 題；單次測驗依分類配額隨機抽取 20 題。
- 3) Logo：三個原始 PNG 均以 Base64 內嵌於 HTML；`assets/` 保留原始檔供追溯。
- 4) 成績傳送：保留 POST iframe 契約，但本快照未填入端點且 `enabled` 為 false；不會傳送個人資料至外部服務。

## 2) 發布前檢查

- 1) 只可發布 `index.html` 與必要的 `assets/` 原始 Logo；不得上傳 PDF、題庫草稿、教師版、GAS 原始碼或憑證。
- 2) 發布前須確認正式 HTML 與快照 index 的 SHA-256 一致。
- 3) GitHub Pages 發布、GAS 啟用或 Notion 寫入前，須依專案工作規則取得明確授權並完成外部驗收。
