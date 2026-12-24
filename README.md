# 簡易空間設計平台（Dorm Design Studio）

獨立於醫學知識庫（`LLM-for-Med` / **波本柚子的酒櫃**）之外的純前端 2D / 3D 空間配置工作台。

## 核心特色

- **三空間預設範本**：內建「房A（422 × 302 × 250 cm）」、「房B（401 × 302 × 250 cm）」與「公共客廳（498 × 283 × 250 cm）」及全戶比例配置總覽，三個空間皆可獨立進行 2D / 3D 物件與天花編輯（**已完全移除所有私人影像紀錄**）。
- **2D 平面／天花板（RCP）雙圖層編輯**：支援拖曳、方向鍵微調（1cm / Shift 5cm）、格線吸附、旋轉 90°、門片迴旋區檢查、冷氣出風區與 3D 碰撞警示。
- **3D 即時預覽**：免套件 Canvas 3D 旋轉縮放視角、前牆剖視、快速視角切換，並即時同步所有公分尺寸與離地高度 Z。
- **零雲端空間佔用（Zero Supabase）**：純前端運作，所有資料僅儲存在使用者自己的瀏覽器 `localStorage` / `sessionStorage`，不連接任何後端資料庫。
- **自由匯出與匯入**：
  - 匯出／拖拉匯入完整全戶三空間 `.json`（`dorm_design_studio_v3.json`）或單空間 `.json`
  - 產生與貼上還原 `DDS3:` 存檔碼（向下相容 `SDS3:`）
  - 匯出 2D SVG 向量圖、平面圖與 3D 圖檔

## 本地開啟與部署

- **直接開啟**：雙擊 `index.html` 即可完全離線運作（已內嵌預編譯之 Tailwind CSS）。
- **GitHub Pages**：推送至 GitHub 後，於 **Settings → Pages** 選擇 `main` 分支根目錄即可發布。
- **Vercel / 主站整合**：亦可將 `index.html` 同步複製至主站 `my-wiki/public/dorm-design-studio/index.html` 透過 `/dorm-design-studio` 分頁內嵌，或於主站設定環境變數 `NEXT_PUBLIC_DORM_STUDIO_URL` 指向本 Repo 部署網址。
