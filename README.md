# Zero-Dependency-Widget
快還要更快，沒時間猶豫 雞點要到了

# ⚡ AI Speed Gauge — AI 推理速度 vs 物理世界對照儀

> **How fast is 110 tokens/sec in the real world?**  
> 一個零依賴（Zero-Dependency）、單一 HTML 檔案的互動式儀表板，將抽象的 LLM 輸出速度（`Tokens/sec`）換算成人類閱讀倍數與現實物理世界速度（市區汽車、高鐵、游隼俯衝、民航客機、音速、衛星與光速）。

![License](https://shields.io)
![Dependencies](https://shields.io)
![HTML5](https://shields.io)

---

## ✨ 特色亮點 (Features)

* **零依賴單檔架構 (Zero-Dependency Single File)**：純原生 HTML5 + CSS3 + Vanilla JS，無需 `npm install`、無外部 CDN 請求，雙擊即開。
* **物理世界速度等效換算 (Real-World Velocity Mapping)**：以人類極限閱讀速度（`7 tokens/s` ≈ 市區車速 `60 km/h`）為基準，即時換算各級模型的物理世界等效時速。
* **對數刻度視覺對照條 (Logarithmic Scale Comparison)**：從 `60 km/h`（汽車）、`300 km/h`（高鐵）、`389 km/h`（游隼俯衝）、`900 km/h`（民航機）、`1,235 km/h`（音速）一路對照到 `10.8 億 km/h`（光速）。
* **體感即時吐字模擬器 (Live Token Stream Simulator)**：按下按鈕即可以目前設定的 `Tokens/sec` 現場模擬程式碼串流輸出速度。
* **隨插即用嵌入 (Iframe-Ready)**：自帶深色儀表板樣式與邊界隔離，可無痛嵌入技術部落格、Notion 或靜態網站。

---

## 📊 速度對照基準 (Speed Benchmarks)

| 級別 | AI 模型 / 硬體等級 | 輸出速度 | 人類閱讀倍數 | 等效物理世界速度 |
| :--- | :--- | :---: | :---: | :--- |
| **人類基準** | 人類快速閱讀極限 | `7 t/s` | `1.0x` | 市區汽車 (`60 km/h`) |
| **本地端推理** | 筆電小模型 / 深度思考模式 | `35 t/s` | `5.0x` | 台灣高鐵 (`300 km/h`) |
| **主流雲端模型** | Claude Sonnet / GPT 標準版 | `110 t/s` | `15.7x` | 民航客機 (`943 km/h`) |
| **極速輕量模型** | Claude Haiku / Gemini Flash | `260 t/s` | `37.1x` | 超音速戰機 (`2,229 km/h`) |
| **專用推理晶片** | Groq LPU / Cerebras WSE | `1,500 t/s` | `214.3x` | 接近近地軌道衛星 (`12,857 km/h`) |

---

## 🚀 快速開始 (Quick Start)

### 1. 本機直接開啟
下載 `ai-speed-gauge.html` 後，直接用任何現代瀏覽器雙擊開啟即可使用。

### 2. 嵌入你的網站 (Embed via Iframe)
將 `ai-speed-gauge.html` 放入網站靜態目錄（如 `public/`），在任何 HTML 或 Markdown 頁面加入：

```html
<iframe
  src="/ai-speed-gauge.html"
  style="width: 100%; max-width: 840px; height: 630px; border: none; background: transparent;"
  loading="lazy">
</iframe>
```

---

## 🛠️ 自訂調整 (Customization)

所有設定皆集中在 `ai-speed-gauge.html` 的 `<script>` 區塊內，你可以輕鬆修改基準參數或新增自己的速度對照物：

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

本專案採用 [MIT License](LICENSE) 授權，歡迎自由修改、嵌入或分享。
