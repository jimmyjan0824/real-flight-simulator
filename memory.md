# memory.md — real-flight-simulator

> 更新日期：2026-12-28
> 記錄「為什麼這樣做」：重要決策、背景與踩過的坑。開發規則看 `CLAUDE.md`，目前進度與待辦看 `process.md`。

## 產品決策

- **定位**：原創作品，主打危險機場、極端天氣的短局挑戰（每局約 5–15 分鐘），不是 RFS 的複製品。原因：手機上的通用飛行模擬已經很擁擠，只靠「買斷、不用訂閱」不足以做出區隔。
- **收費**：買斷制。
- **MVP 不做**：多人連線、全球地圖、客機、ATC、內購 DLC。上架後看銷量再決定。
- **階段 1 是「要不要繼續」的關卡**：iPhone 上飛起來好玩才進階段 2，在這之前不花錢買素材。

## 原訂計畫（2026-11-15）

日期是當時的預估，實際進度以 `process.md` 為準。

| 階段 | 內容 | 預計完成 | 預估花費（NT$） |
|---|---|---|---|
| 0 | 環境建置、專案骨架 | 2026-11-22 | 0 |
| 1 | 飛行原型 | 2026-12-13 | 0 |
| 2 | 一個真實機場（蘭嶼或花蓮，離線地形）、飛機模型、簡易自動駕駛、側風、音效 | 2027-01-17 | 3,000–8,000 |
| 3 | 3 個機場、10–15 個挑戰關卡、星級評分、選單、教學、存檔、效能優化 | 2027-02-28 | 1,000–3,000 |
| 4 | Apple Developer、Game Center、TestFlight、上架 | 2027-04-04 | 3,200–11,000 |

## 技術決策

- **Unity 版本**：6000.3.28f1（Unity 6.3 LTS）。不要退回 6000.0.58f1，Unity Hub 對它有安全性警告。
- **輸入與介面**：使用舊版 Input Manager（`activeInputHandler: 0`）和 IMGUI，沒有安裝 uGUI。Editor 出現的 Input Manager deprecation 提醒可以先不管。
- **飛行模型**：係數加穩定導數，參數接近 C172 等級的螺旋槳小飛機（1000 kg、翼面積 16.2 m²、靜推力 3500 N），物理固定 100 Hz。
- **起落架**：用射線模擬避震，不用 WheelCollider，所以不需要 vehicles 模組。飛機放在 Ignore Raycast 層，避免射線打到自己。
- **開源參考**：可以參考 vazgriz/FlightSimulator 等專案，但程式碼、模型、貼圖、音效的授權要分開確認。該專案偏戰機，氣動參數不能直接套用。

## 踩過的坑

- **iPhone 上地面和跑道變粉紅**：物件都在執行時產生，沒有場景資產引用 shader，打包時就被剔除。解法是把材質放在 `Assets/Resources/FlightSim/DefaultLit.mat`，再複製它來上色。
- **iPhone 上飛機穿過跑道往下掉**（Editor 不會發生）：`CreatePrimitive` 自動加上的碰撞體類別被 Strip Engine Code 移除。解法是在程式裡明確加上碰撞體（`PhysicsUtil`），並用 `Assets/link.xml` 保留物理模組。正常時 Xcode Console 會出現 `Ground collider OK.`。
- **改了 `GameBootstrapper` 的預設值卻沒有效果**：`Main.unity` 已經存了這些序列化欄位（例如 `groundSize`、`runwayLength`），會蓋過程式的預設值，兩邊要一起改。
- **雲端環境不能執行 Unity**：在雲端改的程式都要回到 Mac 編譯，再用 iPhone 實測，才算驗證過。

## 分支與 PR 紀錄

- PR #1（階段 0 骨架）、PR #2（粉紅畫面修正與 README 更正）：2026-11-15 已合併到 `main`。
- PR #3（階段 1 飛行原型）：以 `chore/unity-generated` 為基底，合併時會把 Unity 產生的 ProjectSettings、`.meta` 和 Main 場景一起帶進 `main`。
