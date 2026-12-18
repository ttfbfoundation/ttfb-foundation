# 瓦城泰統慈善基金會官網

**守護家庭，連結世代。** 官網以照片、故事、成果數據與紀實影片，呈現基金會自 2016 年以來的公益行動。

[瀏覽官網](https://ttfb-foundation.vercel.app/) · [查看改版紀錄](./changelog.md) · [Vercel 部署管理](https://vercel.com/ttfbfoundation-1790/ttfb-foundation) · [Supabase 資料管理](https://supabase.com/dashboard/project/wuopqfyyqvevpztlkskf)

目前正式版 **2.2.1** ｜ 2026-12-18 ｜ [網站程式 5841331](https://github.com/ttfbfoundation/ttfb-foundation/commit/5841331b93c862cfa1fd67d8446bb32e5362f888)

**2.2.1 資安強化（已上線）**：安全標頭、圖片右鍵及拖曳保護；保留 2.2.0 公益公告和原執行長標題。CSP 基礎限制強制生效，完整資源來源政策先以 Report-Only 觀察。現有第三方 CDN 程式未替換，避免改版影響。詳見改版紀錄。

## 網站導覽

- [首頁與基金會使命](https://ttfb-foundation.vercel.app/#top)
- [核心使命與執行長的話](https://ttfb-foundation.vercel.app/#mission-values)
- [十年成果數字與專案年表](https://ttfb-foundation.vercel.app/#impact-data)
- [六大公益行動與分類篩選](https://ttfb-foundation.vercel.app/#six-actions)
- [紀實影音與四部影片片單](https://ttfb-foundation.vercel.app/#documentary)
- [溫暖瞬間與活動照片](https://ttfb-foundation.vercel.app/#gallery)
- [基金會資訊與年度報告](https://ttfb-foundation.vercel.app/#transparency)

## 如何更新內容

2.1.0 以基金會於 2026-12-18 提供的新版完整 HTML 覆蓋 [index.html](./index.html)，所有新增功能與內容均保留，僅將 10 張原有圖片的網址替換為 Cloudinary HTTPS 網址。網站沿用單頁 HTML 管理：首頁採單張插畫，沒有沿用 1.2.1 版的照片自動輪播。公益專案、成果數據、影片、活動照片和年度報告皆寫在同一檔案中。既有 Supabase 資料表保留，本版不讀取該表，修改資料庫不會更新正式站。

在專案根目錄執行 `python3 -m http.server 8000 --bind 127.0.0.1`，開啟 [本機預覽](http://127.0.0.1:8000/)。不需編譯。預覽時請連網，以便載入 Tailwind CSS、Chart.js、Lucide、Google Fonts、外部圖片與 YouTube 影片。

## 圖片管理（2.1.0）

官網首頁主視覺、執行長照片與八張相簿圖片已搬遷至 Cloudinary（Cloud Name：`ve7c7xs1`，資料夾：`ttfb-foundation/website`）。在 Cloudinary 媒體庫管理原圖，更新圖片時將新的 HTTPS 交付網址寫入 index.html。YouTube 的影片縮圖和播放來源保留，外部備援圖亦保留。公開圖片網址不需 API Secret。正式站已成功部署並核對全部 10 個 Cloudinary 圖片網址。

## 年度成果報告（2.1.1）

2016 至 2025 年的 10 份報告均已遷移至 Cloudinary 的 `ttfb-foundation/annual-reports` 資料夾。9 份為原始 PDF；2023 年公開副本由 11,824,974 bytes 最佳化為 7,405,587 bytes，僅封面照片重新取樣及高品質壓縮，10 頁文字、連結與頁面尺寸一致，內頁九頁渲染像素完全一致。10 份公開 PDF 均通過 HTTP 200 及完整下載核對，2023 副本下載的 SHA-256 與上傳檔一致。所有 Google Drive 原始檔維持不變，作為備份。基金會確認預覽後已正式發布 2.1.1；Vercel READY，正式網址 HTTP 200，HTML 與核准預覽完全一致，並核對全部 10 個報告網址。

## 限期公益活動公告（2.2.0）

固定導覽列上方新增窄版品牌紅色公告條，連結至台灣世界展望會募款專頁，另開分頁。`index.html` 中的 `campaign-announcement` 可維護公告標題、外部網址及 `data-expires-at` 截止時間。本次顯示至台灣時間 2027-01-31 23:59:59，2027-02-01 00:00:00（UTC+08:00）起由瀏覽器自動隱藏並恢復原版頭高度；不需重新部署。手機版可分兩行；已開啟的前景頁面也會定時檢查，回到分頁時立即重查。以訪客裝置時間為依據。基金會已確認預覽，PR #4 合併至 main；Vercel 正式部署 READY，正式網址 HTTP 200，HTML 與核准預覽完全一致，並核對全部 20 個 Cloudinary 資源網址。

## 歷史版本 2.0.0 已知事項（供追蹤）

- 活動相簿的八張卡片有未填欄位，頁面會顯示 undefined。
- 2025 年報告設有 PDF 網址，2016 至 2024 年的網址仍為佔位符。
- 手機窄螢幕上，首頁部分文字和插畫重疊，閱讀時需留意對比。

## 每次改版的發布清單

1. 核對 GitHub 的 main 分支、正式站與最新改版紀錄。確認本次修改範圍與版本號。
2. 更新網站或資料庫，在桌機和手機檢查導覽、首頁主圖與文字、數字重播、篩選、故事展開、影片頁內播放、相簿及報告連結。確認專案與報告內容和本次核准的 HTML 一致。
3. **每次改版都同步更新 README.md 和 changelog.md**。前者維護目前版本、日期與操作方式，後者按時間倒序記錄變更、測試及部署結果。只改資料庫內容也要記錄。
4. 將變更提交到 GitHub。Vercel 已連接 GitHub；測試分支會自動建立預覽，合併至 main 會自動發布到既有專案 ttfb-foundation。正式合併前先確認預覽。
5. 待 Vercel 顯示 Ready，開啟正式網址複查。本次驗證通過後才標為已上線，並補上對應的網站程式提交連結。未完成的項目留在「尚未發布」。

若需回復舊版，先比對改版紀錄與網站程式提交，再從 Vercel 恢復已驗證的部署。Supabase 資料須另行核對，網站回復不會同步還原資料庫。
