# 🖥️ AI 機房帝國 (AI Data Center Empire) — Roblox 硬核模擬沙盒

一款主打**「極致自由度、真實電工配線與硬體工程」**的次世代 Roblox 寫實模擬經營遊戲。遊戲拒絕簡化的一鍵自動完成，從空配電箱的無熔絲開關配置、點對點物理拉線，到 NVIDIA H100 伺服器組裝、分體水冷接管與 AI 研發團隊稅務經營，全由玩家親手搭建。
 
---
 👉[eng](https://github.com/Qwt108/Technical-Artist/blob/main/eng.md)

 ---
## ✨ 核心玩法特色 (Core Features)

* **⚡ 極致自由配電箱系統 (Custom Breaker Panel & Wiring)**
  * 從全空的 DIN 導軌配電箱起步，自由安裝 **普通無熔絲開關 (MCB)** 與 **漏電斷路器 (ELCB)**。
  * 手動拉設火線、中性線與地線連接端子；接錯會觸發短路火花，負載超標會過載跳電，水冷漏水時僅有正確配置漏電斷路器的迴路能保護昂貴硬體免於燒毀。
* **🔧 全品類真實硬體與分體水冷 (Real-World Hardware & Custom Loop)**
  * 涵蓋消費級至資料中心級硬體：**Intel Xeon / AMD EPYC**、**DDR5 ECC 記憶體**、**NVIDIA RTX 4090 / A100 / H100 / B200**、**CRPS 1+1 冗餘電源供應器 (PSU)**。
  * 支援空冷、AIO 一體式水冷與高自由度**開放式分體水冷**（手動接管連接水泵、冷頭與冷排）。
  * 伺服器預設無畫面，須推來維護螢幕並手動接通電源線與 HDMI 線才能進入系統開機。
* **🧵 物理排線與 ISP 網路基建 (Physics-Based Cable Management)**
  * 採用 `RopeConstraint` 懸鏈線重力物理與理線夾分段固定。
  * 須在虛擬電腦向電信商訂購光纖網路，待物流送達網路接收器並接通光纖與網路線後，機房才具備對外頻寬。
* **🧠 真實 AI 模型研發與企業稅務 (AI R&D, Database & Taxation)**
  * 建置儲存陣列資料庫、招募 AI 演算法工程師與資料科學家團隊、消耗 H100 算力訓練模型並對外提供 API 營收。
  * 內建真實工業用電計費、員工薪資與企業稅務系統，逾期未繳將面臨罰款或資產查封。
* **🤝 最多 9 人連線協作與權限控管 (9-Player Co-op)**
  * 單服支援 9 個獨立機房區塊，內建細膩的權限白名單（訪客 / 水電工程師 / 合夥人），可與好友分工拉線、組裝硬體並防範惡意破壞。

---

## 📂 專案架構 (Project Structure)

本專案採用 **[Rojo](https://rojo.space)** 進行標準化 Luau 模組開發與版本控制：

```text
├── default.project.json          # Rojo 專案映射設定檔
├── src/
│   ├── shared/
│   │   └── Catalog.luau          # 全品類硬體規格、功耗、算力與電氣元件資料庫
│   ├── server/
│   │   ├── Main.server.luau      # 伺服器端主入口與 RemoteEvent 網路驗證
│   │   ├── Core/
│   │   │   ├── Simulation.luau   # 核心模擬引擎（電路圖論追蹤、散熱、AI 訓練與稅務結算）
│   │   │   └── SaveStore.luau    # 玩家機房與資產持久化儲存系統
│   │   └── Services/
│   │       └── PlotService.luau  # 9 人機房區塊分配與協作權限控管服務
│   └── client/
│       └── Main.client.luau      # 客戶端物理拉線預覽、硬體組裝互動與 UI 控制
└── tests/
    ├── run.luau                  # Luau 核心邏輯單元測試腳本
    └── smoke.py                  # 自動化冒煙測試腳本 (Smoke Test)
```

---

## 🚀 快速開始與本地開發 (Getting Started)

### 1. 環境需求
* [Roblox Studio](https://roblox.com)
* [Rojo](https://rojo.space) (建議 v7.4+)
* Python 3.10+ (用於執行自動化測試)

### 2. 啟動 Rojo 同步
在專案根目錄開啟終端機，啟動本地伺服器：
```bash
rojo serve default.project.json
```
接著開啟 Roblox Studio，點擊 **Plugins -> Rojo -> Connect** 即可即時同步 `src/` 內的程式碼。

### 3. 執行自動化測試 (Testing)
專案內建冒煙測試腳本以確保核心模組（`Catalog`、`Simulation`、`PlotService`）運作正常：
```bash
python tests/smoke.py
```

---

## 🛠️ 技術棧 (Tech Stack)
* **語言**：Luau (Strict Type Checking)
* **同步與建置工具**：Rojo
* **渲染與物理**：Roblox Future Lighting、PBR SurfaceAppearance、RopeConstraint 物理系統
