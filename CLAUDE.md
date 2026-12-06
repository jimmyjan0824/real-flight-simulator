# CLAUDE.md — real-flight-simulator

原創 iOS 飛行模擬遊戲（MVP），主打「危險機場 / 極端天氣」短時挑戰。Unity 6 LTS + C#，**Code-First**：`Main.unity` 只有一個 `GameBootstrapper`，相機、燈光、地面、跑道、飛機、HUD 全部在執行時由程式產生。

## 結構

| 路徑 | 內容 |
|---|---|
| `Assets/Scripts/GameBootstrapper.cs` | 進入點：建立世界、飛機、相機、操控、HUD |
| `Assets/Scripts/Flight/` | `AircraftController`（升力、阻力、推力、力矩、襟翼、配平）、`LandingGear`（射線式起落架）、`AircraftBuilder`、`LandingJudge`（起飛 / 接地 FPM / 墜毀判定） |
| `Assets/Scripts/Controls/FlightInput.cs` | 觸控搖桿、傾斜操控、油門、按鈕；Editor 用鍵盤 |
| `Assets/Scripts/CameraRig/`, `UI/`, `World/`, `Rendering/` | 相機、HUD（IMGUI）、跑道 / 物理工具、材質 |
| `Assets/Editor/BuildScript.cs` | iOS Player 設定（Bundle ID、iOS 15、IL2CPP、橫向、自動簽署）+ 命令列打包；選單 `FlightSim > …` |
| `Assets/Resources/` | 打包時要保留的材質（避免 iOS 上 shader 被剔除變粉紅） |
| `Assets/link.xml` | IL2CPP stripping 保留設定（避免碰撞體被剝除） |
| `scripts/build_ios.sh` | 命令列打包成 Xcode 專案（`build/iOS/`），log 在 `build/unity_build_ios.log` |

## 常用指令

```bash
./scripts/build_ios.sh                                   # 打包前要先關掉 Unity Editor
BUNDLE_ID=com.xxx.flightsim IOS_TEAM_ID=XXXXXXXXXX ./scripts/build_ios.sh
UNITY_PATH=".../Unity.app/Contents/MacOS/Unity" ./scripts/build_ios.sh
```

Editor 測試：開 `Assets/Scenes/Main.unity` → Play；鍵盤 W/S 俯仰、A/D 滾轉、Q/E 方向舵、Shift/Ctrl 油門、F 襟翼、B 煞車、[ ] 配平、V 視角、M 操控、R 重設、T 進場。

## 規則與注意事項

- **不要在場景裡手動擺物件**；新功能都由程式建立，掛在 `GameBootstrapper` 流程裡。
- iOS 設定只改 `BuildScript.ApplyIOSSettings()`，不要手改 `ProjectSettings/*.asset` 的 YAML（每次打包會被覆蓋）。
- 新增 `.cs` 檔或資料夾後，Unity 會產生 `.meta`，**`.meta` 必須一起 commit**。
- 會在 iOS 上用到的 shader / 材質要放 `Resources/` 或被引用，否則會被剔除（粉紅畫面）；用到反射或只在執行期新增的元件要考慮 `link.xml`。
- 遊戲內文字暫時用英文（iOS 上預設字型不保證有中文）。
- 只能使用原創或確認授權的素材；上架前全部替換為自有素材。
- 使用者用免費 Personal Team 在實機測試；說明文件寫給 Mac 新手，步驟具體、繁體中文。
- 一個階段一個分支（`stage0/…`、`stage1/flight-prototype`），完成驗收後合併到 `main`。
