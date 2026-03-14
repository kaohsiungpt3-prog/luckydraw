# 🎰 企業抽獎系統 — 雲端版

透過網際網路，讓任何裝置都能連線進入同一個抽獎房間。

---

## ✨ 雲端版特色

| 功能 | 說明 |
|------|------|
| 🌐 跨網際網路 | 不限區域網路，手機、平板、電腦皆可連入 |
| 🏠 多房間 | 每個活動建立獨立房間，資料互不干擾 |
| 🔒 密碼保護 | 可為房間設定密碼，防止外人誤入 |
| 💾 雲端持久化 | 資料儲存於伺服器，重啟不遺失 |
| 🔄 即時同步 | WebSocket 即時同步，所有裝置同步顯示抽獎結果 |

所有抽獎功能（參與者管理、獎項批次匯入、背景主題、音效、身分證後五碼驗重等）與單機版及區域網路版完全一致。

---

## 🚀 部署至雲端（推薦：Render）

### 方式一：Render（免費方案可用）

1. 前往 [render.com](https://render.com) 並登入
2. 點擊 **New → Web Service**
3. 連結你的 GitHub repo（先把這個資料夾 push 上去）
4. 設定如下：
   - **Environment**：`Node`
   - **Build Command**：`npm install`
   - **Start Command**：`node server.js`
5. 按 **Deploy**，幾分鐘後取得公開 URL

> ⚠️ Render 免費方案閒置 15 分鐘後會休眠，首次訪問較慢，付費方案無此限制。

---

### 方式二：Railway

1. 前往 [railway.app](https://railway.app)
2. **New Project → Deploy from GitHub repo**
3. 選擇你的 repo，Railway 會自動偵測 Node.js 並部署
4. 部署完成後至 **Settings → Domains** 取得公開 URL

---

### 方式三：本機測試（需 Node.js 18+）

```bash
npm install
node server.js
# 開啟 http://localhost:3000
```

---

## 🏠 使用流程

1. 開啟網頁後進入**房間大廳**
2. **建立房間**：輸入房間名稱（英數、中文、`-_`，2-20字）+ 可選密碼
3. **加入房間**：輸入已存在的房間名稱，有密碼者需輸入密碼
4. **房間列表**：查看目前所有房間，點擊即可加入
5. 進入房間後功能與其他版本完全相同

---

## 📁 檔案結構

```
lottery-cloud/
├── server.js        ← 雲端伺服器（Express + WebSocket + 多房間）
├── index.html       ← 前端（含房間大廳 UI）
├── package.json     ← 依賴：express, ws, bcryptjs
├── data/            ← 自動建立，儲存房間資料（rooms.json）
└── README.md
```

---

## ⚙️ 環境變數

| 變數 | 預設值 | 說明 |
|------|--------|------|
| `PORT` | `3000` | 伺服器監聽埠（Render/Railway 會自動設定） |
| `DATA_DIR` | `./data` | 資料儲存目錄 |

---

## 📝 注意事項

- Render / Railway 等免費方案的檔案系統為**暫時性**，重新部署後 `data/` 目錄可能清空。建議活動結束後在系統內**匯出完整資料（JSON）**備份。
- 如需持久化儲存，可升級付費方案或使用外部資料庫（MongoDB / PostgreSQL）。
- LOGO 圖片與背景圖片以 Base64 格式儲存於 JSON，建議圖片小於 2MB。
