# 官網改版紀錄

[專案說明](./README.md) · [正式網站](https://ttfb-foundation.vercel.app/) · [GitHub 提交歷程](https://github.com/ttfbfoundation/ttfb-foundation/commits/main/)

最新版本排在最上方，日期以台灣時間為準。首次整理於 2026-12-15，依兩次已上線的程式提交補編版本號。版本號用於文件追蹤，未建立 Git 標籤。

每次改版同時更新本檔與 [README.md](./README.md)。新增功能調升次版本，修正或內容更新調升修訂號，重大不相容變更調升主版本。單純整理文件不變更網站版本。

## 尚未發布

目前沒有待發布的網站變更。

## 2.2.1 ｜ 2026-12-18 ｜ 官網資安強化

**已上線** · [網站程式 5841331](https://github.com/ttfbfoundation/ttfb-foundation/commit/5841331b93c862cfa1fd67d8446bb32e5362f888) · [Vercel 正式部署](https://vercel.com/ttfbfoundation-1790/ttfb-foundation/9HEixBYjuLZH7p9TTUVnLuzUEAcA)

- 以正式版 2.2.0 為基礎，保留限期公益活動公告、原執行長標題、所有文字、版面、功能及 20 個 Cloudinary 網址。加入委派式圖片 contextmenu 與 dragstart 防護，不限制文字、一般連結或 PDF 下載；無法防止截圖或直接網址取圖。
- 新增 vercel.json：X-Frame-Options DENY、nosniff、Referrer-Policy、Permissions-Policy；基礎 CSP 強制限制 frame-ancestors、object-src、base-uri、form-action；資源來源完整政策先用 Report-Only 模式（無遠端回報收集端點，供瀏覽器主控台檢查）。既有 HTTPS/HSTS 保留。
- 著作權聲明已存在，維持原文。外部資源檢查發現 Tailwind Play CDN 為開發用途，Chart.js 及 Lucide 版本未固定且未設 SRI，建議後續獨立改版改用編譯 CSS、固定並驗證第三方版本。本版只檢查、不替換依賴；無法據此宣稱無已知漏洞。
- Vercel 目前無自訂防火牆設定，預設平台防護生效；未調整防火牆、帳號、Cloudinary 或 Supabase，未升級方案。基金會確認預覽並核准正式發布，PR #5 已合併至 main。正式部署 READY、HTTP 200、HTML 與核准預覽完全一致，六項安全標頭及既有 HSTS 均確認，20 個 Cloudinary 網址保留。JavaScript 語法及圖片右鍵/拖曳的模擬事件測試通過；未另行完成瀏覽器全功能測試及完整 CSP 相容性驗證，因此完整資源政策維持 Report-Only，無遠端回報收集端點。

## 2.2.0 ｜ 2026-12-18 ｜ 限期公益活動公告條

**已上線** · [網站程式 7f33b9d](https://github.com/ttfbfoundation/ttfb-foundation/commit/7f33b9d975ac1329140280b2e540f9520df5a148) · [Vercel 正式部署](https://vercel.com/ttfbfoundation-1790/ttfb-foundation/41r1pTyhWJzLEkzdPR3bxSoENv3e)

- 依基金會選擇的 A 方案，在固定導覽列上方新增品牌紅色窄版公告條；桌面一行、手機可分兩行。顯示「愛心募集至 2027.01.31｜部落的新鮮蔬菜，支持媽媽自立」，整條連結至台灣世界展望會募款專頁（另開分頁）。
- 截止時間明確採用台灣 UTC+08:00：2027-02-01 00:00 起隱藏，並同步恢復公告高度與首屏原始間距。前景分頁定時檢查，回到分頁時重新檢查；依訪客裝置時間判斷。
- 已通過截止前一秒、截止瞬間及截止後時間判斷，模擬跨越截止時間時公告隱藏、額外高度歸零。反向比對確認既有 HTML 及 20 個 Cloudinary 網址均未變更。基金會已確認預覽無誤並核准正式發布；PR #4 已合併至 main，Vercel 正式部署 READY，正式網址 HTTP 200，HTML 與核准預覽完全一致。未另行逐一測試正式站的全部互動功能或實機手機顯示。

## 2.1.1 ｜ 2026-12-18 ｜ 年度成果 PDF 遷移

**已上線** · [網站程式 f473dbf](https://github.com/ttfbfoundation/ttfb-foundation/commit/f473dbfd6ed15b94efb937fc6224be7596645dc6) · [Vercel 正式部署](https://vercel.com/ttfbfoundation-1790/ttfb-foundation/HMHuzuGR9pjMZPp4MwXNnYFe4AmS)

- 2016～2025 年共 10 份年度報告均已上傳至 Cloudinary，公開下載 HTTP 200。除 2023 年以外的 9 份維持原始 PDF。
- 2023 年 PDF 原檔 11,824,974 bytes，公開副本最佳化為 7,405,587 bytes；封面照片由 6000 × 3375 縮至 2400 × 1350 像素，品質 89 JPEG。其餘九頁渲染像素一致，所有頁面文字、連結和尺寸相同，下載 SHA-256 與上傳副本一致。原始 Google Drive 報告保留。
- 官網只替換 10 個年度報告網址，原版面、功能及資料不變；反向比對完全一致。基金會確認預覽無誤後核准發布；PR #2 已合併至 main，Vercel 正式部署 READY，正式網址 HTTP 200，HTML 與核准預覽完全一致，並核對全部 10 個 Cloudinary PDF 及 10 張圖片網址。未另行逐一測試正式站所有互動功能。

## 2.1.0 ｜ 2026-12-18 ｜ 新版官網 HTML 與 Cloudinary 圖片整合

**已上線** · [網站程式 c12ad9c](https://github.com/ttfbfoundation/ttfb-foundation/commit/c12ad9cc83b389c7fb9e5fb88caaabf518cf4f4a) · [Vercel 正式部署](https://vercel.com/ttfbfoundation-1790/ttfb-foundation/7JYCaQDSfkSbBsFsGFxwuFwjW11i)

- 10 張既有官網圖片已成功上傳至 Cloudinary，並將首頁、執行長及相簿的主要圖片網址改為 Cloudinary HTTPS 網址。保留原圖與既有外部備援、YouTube 影片縮圖及年度報告連結。
- 改用基金會提供的新版完整 HTML（貼上的文字 (1)(2).txt），保留其所有新增功能、版面與文案；相較於該附件僅替換 10 處圖片網址。反向比對與內嵌 JavaScript 語法檢查通過。未變更 Supabase 資料。
- 基金會確認預覽無誤後核准發布；PR #1 已合併至 main，Vercel 正式部署 READY，正式網址 HTTP 200，HTML 含全部 10 個 Cloudinary 網址，main 的 index.html 與核准預覽版本完全一致。未另行逐一測試正式站所有互動功能。

## 2.0.0 ｜ 2026-12-15 ｜ 完整替換官網 HTML

**已上線** · [網站程式 0faf973](https://github.com/ttfbfoundation/ttfb-foundation/commit/0faf973ea1de9089e7bbba4191819b4a0b98f8f3) · [與前版比較](https://github.com/ttfbfoundation/ttfb-foundation/compare/3bc5045575f538651b140e5d0603144e88e76cc0...0faf973ea1de9089e7bbba4191819b4a0b98f8f3)

- 使用基金會提供的「貼上的文字 (1).txt」完整替換 index.html，沿用原 Vercel 網址。前一版可從 [1.2.1 程式](https://github.com/ttfbfoundation/ttfb-foundation/commit/3bc5045575f538651b140e5d0603144e88e76cc0) 查閱。
- 改為單幅首頁插畫與 HTML 內建專案內容，未沿用自動輪播與 Supabase 讀取程式。資料庫未變更。
- 通過 JavaScript 語法檢查，正式站核對桌機與手機七個區塊、四部影片、八張相簿卡片及十個年度入口。附件中相簿欄位顯示 undefined，2016 至 2024 年報告未填網址，手機首頁部分文字與插畫重疊。依原檔保留。

## 1.2.1 ｜ 2026-12-15 ｜ 執行長的話移至首頁第二區

**已上線** · [網站程式 3bc5045](https://github.com/ttfbfoundation/ttfb-foundation/commit/3bc5045575f538651b140e5d0603144e88e76cc0) · [與前版比較](https://github.com/ttfbfoundation/ttfb-foundation/compare/a80280640bec73e30d643e09938ac79e1051cbee...3bc5045575f538651b140e5d0603144e88e76cc0)

- 「執行長的話」移到首頁照片輪播正下方，保留吳丹鳳執行長照片與〈從一張餐桌開始〉原文。接續顯示十年成果與六大公益行動。
- 已在正式站核對桌機與手機的區塊順序、照片及標題。輪播程式和 Supabase 資料未變更。

## 1.2.0 ｜ 2026-12-15 ｜ 首頁照片自動輪播

**已上線** · [網站程式 a802806](https://github.com/ttfbfoundation/ttfb-foundation/commit/a80280640bec73e30d643e09938ac79e1051cbee) · [與前版比較](https://github.com/ttfbfoundation/ttfb-foundation/compare/33ae870d4eb98c5af11a58c329ade1726ebc090f...a80280640bec73e30d643e09938ac79e1051cbee)

- 首頁四張照片每 5 秒依序淡入切換，同步更新編號及活動名稱。保留上一張、下一張，新增暫停與繼續功能。
- 分頁隱藏時停止計時，回到頁面後依原先設定繼續。裝置開啟「減少動態效果」時預設暫停。
- 正式站確認四張照片依序顯示，測試暫停、手動從第四張切回第一張、續播，並檢查手機版面。未變更 Supabase 資料庫。

## 1.1.0 ｜ 2026-12-15 ｜ 影片頁內播放與互動效果

**已上線** · [網站程式 33ae870](https://github.com/ttfbfoundation/ttfb-foundation/commit/33ae870d4eb98c5af11a58c329ade1726ebc090f) · [與前版比較](https://github.com/ttfbfoundation/ttfb-foundation/compare/7aee021454ae30d68b3cc7e22aa684f3e02d49c6...33ae870d4eb98c5af11a58c329ade1726ebc090f)

### 訪客看得到的改變

- 四部紀實影片共用一個 YouTube 內嵌播放器。點選片單即可在原頁切換，支援手機與全螢幕播放。
- 加入首頁圖片浮動、愛心動畫、捲動淡入與減少動態效果設定。
- 十年成果區提供六項數字重播與七項專案推動年數長條圖。
- 六大公益行動可依服務對象篩選，逐項或全部展開、收合。
- 活動相簿可分類、放大、左右翻頁及閱讀圖說。基金會宗旨和年度報告區可展開收合。

### 資料與驗證

- 沿用 Supabase 既有資料表，未變更結構。年表統計區間為 2016 至 2025 年，各成果數字依個別專案期間計算。
- 在正式站逐一試播四部影片，確認可在原頁切換。另測試手機版面、數字重播、專案篩選與展開、相簿分類和翻頁。

## 1.0.0 ｜ 2026-12-15 ｜ 新版官網首次上線

**已上線** · [網站程式 7aee021](https://github.com/ttfbfoundation/ttfb-foundation/commit/7aee021454ae30d68b3cc7e22aa684f3e02d49c6)

### 初版內容

- 建立響應式單頁網站，採用基金會紅、米白底與公益活動照片，提供桌機和手機導覽。
- 上線首頁輪播、成果數據、六大公益故事、基金會介紹、執行長寄語、影音、活動相簿和聯絡資訊。
- 保留 Google Sites 原站與歷年報告入口。照片沿用外部圖床。

### 資料與驗證

- 建立 GitHub 私有程式庫，手動部署至 Vercel 正式環境。
- 建立 Supabase 的 public.foundation_stories 資料表，啟用資料列層級安全性，訪客僅可讀取已發布的故事。加入六筆專案資料及前端備援。
- 正式站確認由 Supabase 讀取六筆故事，測試桌機與手機版面、首頁輪播、導覽選單與故事詳情。
