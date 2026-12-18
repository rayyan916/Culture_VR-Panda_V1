# 中華文化國民教育 AI VR 體驗（熊貓 × 秦朝兵馬俑）

這是一個專為 **iPad 及手機瀏覽器** 設計的輕量級單頁 3D WebVR 互動教學原型，無需安裝任何 App，直接上載至 **GitHub Pages** 即可讓全班學生透過連結或 QR Code 體驗。

## 功能特色

* **雙主題 3D 場景自由切換**
  * 🐼 **四川熊貓竹林**：360° 竹林環境、可點擊互動的 3D 大熊貓（揮手吃竹動畫）及 4 個保育與生態知識熱點。
  * ⚔️ **秦朝兵馬俑坑**：秦軍軍陣、搖曳青銅火盆、可點擊啟動 AI 全息掃描的 3D 將軍俑及 4 個歷史考古熱點。
* **專為 iPad / 手機優化**
  * 支援單指拖曳 360° 環視、鎖定畫面防誤觸縮放。
  * 支援 **陀螺儀體感模式**（已處理 iOS Safari 權限請求）及 **雙眼 VR 眼鏡模式**（可配合平價 Google Cardboard 使用）。
* **AI 元宇宙導賞員 + 雙語語音導覽**
  * 內建「四川熊貓保育員 AI」及「秦朝工匠大師 AI」互動答問（無需付費 API Key，課堂零延遲、零額度限制）。
  * 支援瀏覽器內建 **粵語 / 普通話** 語音朗讀。
* **課堂即時小測驗**
  * 內建探索進度追蹤（0/8 熱點）及 4 題即時回饋文化挑戰。

## 如何上載至 GitHub Pages（3 分鐘完成）

1. 登入 [GitHub](https://github.com/)，按右上角 `+` → **New repository**。
2. 輸入儲存庫名稱（例如 `chinese-culture-vr`），選擇 **Public**，然後按 **Create repository**。
3. 解壓此檔案包，點擊 **uploading an existing file**，將 `index.html` 與 `README.md` 直接拖曳上載，按 **Commit changes**。
4. 進入該儲存庫的 **Settings** → 左側選單點選 **Pages**。
5. 在 **Branch** 下拉選單選擇 `main`（資料夾維持 `/ (root)`），按 **Save**。
6. 等待約 1–2 分鐘，頁面上方會出現專屬 HTTPS 網址（例如 `https://你的帳號.github.io/chinese-culture-vr/`）。

> **小提示**：iOS Safari 的陀螺儀體感功能必須在 **HTTPS** 安全網址下才會啟用，使用 GitHub Pages 剛好會自動提供 HTTPS，學生掃描 QR Code 即可流暢體驗。

## 如何自訂內容

打開 `index.html`，搜尋以下變數即可輕鬆修改成其他課題：
* `SCENE_DATA`：修改熱點標題、介紹文字、冷知識或座標位置。
* `AI_KB`：新增 AI 導賞員的關鍵字與回覆內容。
* `QUIZ_DATA`：修改或增加課堂測驗題目。
