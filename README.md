# 瓦城泰統慈善基金會官網

**守護家庭，連結世代。** 官網以照片、故事、成果數據與紀實影片，呈現基金會自 2016 年以來的公益行動。

[瀏覽官網](https://ttfb-foundation.vercel.app/) · [查看改版紀錄](./changelog.md) · [Vercel 部署管理](https://vercel.com/ttfbfoundation-1790/ttfb-foundation) · [Supabase 資料管理](https://supabase.com/dashboard/project/wuopqfyyqvevpztlkskf)

目前正式版 **1.2.1** ｜ 2026-12-15 ｜ [網站程式 3bc5045](https://github.com/ttfbfoundation/ttfb-foundation/commit/3bc5045575f538651b140e5d0603144e88e76cc0)

## 網站導覽

| 區域 | 訪客可以做什麼 |
| --- | --- |
| [首頁](https://ttfb-foundation.vercel.app/) | 四張活動照片每 5 秒自動淡入切換，可暫停、續播或手動切換。分頁隱藏時暫停，開啟「減少動態效果」時預設不自動播放。 |
| [關於我們・執行長的話](https://ttfb-foundation.vercel.app/#about) | 首頁第二區，閱讀成立緣起、合作夥伴介紹與執行長寄語。 |
| [十年成果](https://ttfb-foundation.vercel.app/#impact) | 重播六項成果數字，點選七項專案長條查看各自的推動年數與說明。 |
| [公益行動](https://ttfb-foundation.vercel.app/#projects) | 依服務對象篩選六個專案，逐項或一次展開故事。 |
| [紀實影音](https://ttfb-foundation.vercel.app/#films) | 在同一頁選看四部 YouTube 影片，支援全螢幕播放。 |
| [活動相簿](https://ttfb-foundation.vercel.app/#moments) | 分類瀏覽、放大照片，使用按鈕或方向鍵翻頁。 |
| [年度報告](https://ttfb-foundation.vercel.app/#reports) | 展開說明，前往原 Google Sites 查閱 2016 至 2025 年報告。 |

## 如何更新內容

網站採單頁設計，HTML、CSS 與 JavaScript 均在 [index.html](./index.html)。無須安裝前端套件或編譯。可在專案根目錄執行 `python3 -m http.server 8000 --bind 127.0.0.1`，再開啟 [本機預覽](http://127.0.0.1:8000/)。

| 要修改的內容 | 維護位置與注意事項 |
| --- | --- |
| 公益故事 | 在 Supabase 的 **public.foundation_stories** 編輯。依 id 排序，published 為 true 才供訪客讀取。網站訪客只有已發布資料的讀取權限。 |
| 專案文字與照片 | category、title、intro、story 分別是分類文字、標題、簡介與故事。photo 對應程式中的 photos 陣列索引。篩選分組另依 id 設定，新增專案時須一併調整。 |
| 成果數字 | amount 與 unit 為數值和單位。鱸魚捐贈量、失智照護年數、tracks 年表和部分說明文字另寫在程式中。更新前核對各項統計期間，避免混用不同年度。 |
| 影片與相簿 | 更新播放器預設影片、片單網址、縮圖、標題與相簿圖說。照片沿用外部圖床，換圖後需確認正式站能正常載入。 |

**備援資料**　Supabase 讀取失敗或超時時，網站會改用 index.html 內的 backup。修改公開資料時同步更新備援。撤下內容時也要移除備援中的對應資料。請勿把草稿、個資、資料庫密碼或服務端密鑰寫入前端或文件。

## 每次改版的發布清單

1. 核對 GitHub 的 main 分支、正式站與最新改版紀錄。確認本次修改範圍與版本號。
2. 更新網站或資料庫，在桌機和手機檢查導覽、首頁自動輪播與暫停、數字重播、篩選、故事展開、影片頁內播放、相簿及報告連結。確認六個專案正常讀取，並核對資料是否來自 Supabase。
3. **每次改版都同步更新 README.md 和 changelog.md**。前者維護目前版本、日期與操作方式，後者按時間倒序記錄變更、測試及部署結果。只改資料庫內容也要記錄。
4. 將變更提交到 GitHub。現行 Vercel 採手動部署，請將對應版本的 index.html 部署到既有專案 ttfb-foundation。僅修改文件時不需重新部署網站。
5. 待 Vercel 顯示 Ready，開啟正式網址複查。本次驗證通過後才標為已上線，並補上對應的網站程式提交連結。未完成的項目留在「尚未發布」。

若需回復舊版，先比對改版紀錄與網站程式提交，再從 Vercel 恢復已驗證的部署。Supabase 資料須另行核對，網站回復不會同步還原資料庫。
