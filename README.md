# 沖繩・南國自駕慢遊 — 離線可用的行程 PWA

純前端，無框架、無建置步驟、無後端、不需任何 API Key。格式參考自「台南・府城慢行」專案。

```
index.html            主程式（HTML + CSS + JS 全部在這裡）
data.js               ← 只需要改這個檔案
manifest.webmanifest  PWA 安裝設定
sw.js                 Service Worker（離線快取）
icon-192.png / icon-512.png / maskable-512.png   圖示
```

⚠️ **這是一份可重複使用的未來行程範本**：`data.js` 裡的日期、航班、飯店、租車資訊都是範例，不是任何一次已完成旅行的真實訂位。出發前請替換成你自己的資料。

---

## 1. 本機執行

Service Worker 不能用 `file://` 開啟，必須走 http。`localhost` 是唯一豁免 HTTPS 的來源。

```bash
python -m http.server 8000
```

瀏覽器開 `http://localhost:8000`

---

## 2. 改成你的行程

只動 `data.js`：

| 欄位 | 說明 |
|---|---|
| `startDate` | 出發日 `YYYY-MM-DD`。**其餘所有日期自動推算** |
| `transport` | 去回程航班，`dayIndex` 是第幾天（0 起算） |
| `carRental` | 租車公司、取還車時間地點、必帶文件 |
| `stays` | 住宿；`checkIn/checkOut` 為第幾天 |
| `days[].stops[]` | 每日行程，`addr` 為導航用地址文字，`mapcode` 供日本車機導航輸入（Google Maps 網址用不到） |
| `regions` | 景點總覽（北部/中部/南部），供自由替換每日行程用 |
| `food` | 美食清單，依地區分組 |
| `phrases` | 常用日文，附發音按鈕（瀏覽器 Web Speech API） |
| `weatherPlan` | 通用天候備案原則（颱風/大雨），非特定日期 |
| `checklist` | 行前準備勾選清單 |

**地址／MAPCODE 來源**：整理自先前的 Google MyMaps 匯入表，原始資料已標註多處「不同來源座標有落差」的項目，出發前務必自行以 Google Maps 核對一次。

---

## 3. 部署（要有 HTTPS 才能安裝成 App）

**GitHub Pages**
```bash
git init && git add . && git commit -m "okinawa trip template"
git branch -M main
git remote add origin git@github.com:<你的帳號>/<repo>.git
git push -u origin main
# GitHub → Settings → Pages → Source: main / (root)
```

**Cloudflare Pages**：直接把資料夾拖進 Pages 的 Direct Upload。

---

## 4. 已知限制

- **地圖圖磚不離線**。導航會把你踢到 Google Maps App，那一段要網路。
- **iOS 的快取可能被系統清除**，出發前一天實機開一次最保險。
- **改了檔案要更新版本號**。`sw.js` 第一行的 `okinawa-v1` 要改成 `v2`、`v3`…，否則使用者一直拿到快取的舊版。
- **導航一律用地址文字搜尋**，不是精確座標；MAPCODE 只給日本租車導航機用，無法餵給 Google Maps 網址。
- **日文發音**需要瀏覽器 Web Speech API 與網路載入語音引擎，離線時可能無聲音。
