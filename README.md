# ⚡ AI Speed Gauge — AI 推理速度 vs 物理世界對照儀

> **How fast is 110 tokens/sec in the real world?**  
> 一個零依賴（Zero-Dependency）、單一 HTML 檔案的互動式儀表板，將抽象的 LLM 輸出速度（`Tokens/sec`）換算成人類閱讀倍數與現實物理世界速度（市區汽車、高鐵、游隼俯衝、民航客機、音速、衛星與光速），並內建晶片功耗（TDP）與氣冷／液冷散熱對照。

---

## ✨ 特色亮點 (Features)

* **零依賴單檔架構 (Zero-Dependency Single File)**：純原生 HTML5 + CSS3 + Vanilla JS，無需 `npm install`、無外部 CDN 請求，雙擊即開。
* **物理世界速度等效換算 (Real-World Velocity Mapping)**：以人類極限閱讀速度（`7 tokens/s` ≈ 市區車速 `60 km/h`）為基準，即時換算各級模型的物理世界等效時速。
* **晶片功耗與散熱方式對照 (Thermal & Cooling Comparison)**：內建單顆晶片 TDP、核心溫度特徵、記憶體熱源架構（HBM 搬運 vs 片上 SRAM）與氣冷／液冷需求即時切換。
* **對數刻度視覺對照條 (Logarithmic Scale Comparison)**：從 `60 km/h`（汽車）、`300 km/h`（高鐵）、`389 km/h`（游隼俯衝）、`900 km/h`（民航機）、`1,235 km/h`（音速）一路對照到 `10.8 億 km/h`（光速）。
* **體感即時吐字模擬器 (Live Token Stream Simulator)**：按下按鈕即可以目前設定的 `Tokens/sec` 現場模擬程式碼串流輸出速度。
* **隨插即用嵌入 (Iframe-Ready)**：自帶深色儀表板樣式與邊界隔離，可無痛嵌入技術部落格或靜態網站。

---

## 📊 速度與散熱基準對照 (Speed & Thermal Benchmarks)

| 級別 | AI 模型 / 硬體等級 | 輸出速度 | 等效物理世界速度 | 單顆功耗 (TDP) | 核心溫度與散熱方式 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **人類基準** | 人類快速閱讀極限 | `7 t/s` | 市區汽車 (`60 km/h`) | `15W – 35W` | `40°C – 55°C`（自然／被動散熱） |
| **本地端推理** | 筆電小模型 / 重思考 | `35 t/s` | 台灣高鐵 (`300 km/h`) | `35W – 120W` | `65°C – 85°C`（筆電風扇／氣冷） |
| **主流雲端模型** | Claude Sonnet / GPT | `110 t/s` | 民航客機 (`943 km/h`) | `400W – 700W` | `70°C – 82°C`（氣冷／混合散熱） |
| **旗艦 GPU 高吞吐** | 旗艦 GPU 叢集 (HBM3e) | `260 t/s` | 超音速戰機 (`2,229 km/h`) | `700W – 1,000W+` | `75°C – 85°C+`（直接液冷 Liquid Cooling） |
| **專用推理晶片** | Groq LPU (片上 SRAM) | `1,500 t/s` | 近地軌道衛星 (`12,857 km/h`) | `185W – 375W / 顆` | `55°C – 70°C`（氣冷為主，多晶片串聯） |

---

## 🚀 快速開始 (Quick Start)

### 1. 本機直接開啟
下載 `index.html` 後，直接用任何現代瀏覽器雙擊開啟即可使用。

### 2. 嵌入你的網站 (Embed via Iframe)
將 `index.html` 放入網站靜態目錄（如 `public/` 或啟用 GitHub Pages），在任何 HTML 頁面加入：

```html
<iframe
  src="/index.html"
  style="width: 100%; max-width: 840px; height: 760px; border: none; background: transparent;"
  loading="lazy">
</iframe>
```

---

## 🛠️ 自訂調整 (Customization)

所有設定皆集中在 `index.html` 的 `<script>` 區塊內，你可以輕鬆修改基準參數或新增自己的速度對照物：

```javascript
const HUMAN_BASE_TPS = 7;   // 人類閱讀基準 (tokens/sec)
const HUMAN_BASE_KMH = 60;  // 基準對應物理時速 (km/h)

const benchmarks = [
  { name: "市區汽車 (60 km/h)", kmh: 60, color: "#64748b" },
  { name: "台灣高鐵 (300 km/h)", kmh: 300, color: "#0ea5e9" },
  { name: "游隼俯衝 (389 km/h)", kmh: 389, color: "#14b8a6" },
  // 在此自由新增你的速度對照刻度...
];
```

---

## 📄 授權條款 (License)

本專案採用 MIT License 授權，歡迎自由修改、嵌入或分享。
