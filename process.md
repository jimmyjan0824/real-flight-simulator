# process.md — real-flight-simulator

> 更新日期：2026-12-06

## 目前狀態

- 目前分支：`stage1/flight-prototype`（尚未合併到 `main`）
- 最新修正：iOS 上飛機穿過地面（碰撞體被 IL2CPP 剝除）→ 加入 `link.xml`、`PhysicsUtil.cs`
- 工作目錄未提交：`ProjectSettings/ProjectSettings.asset` 有修改、`Assets/link.xml.meta`、`Assets/Scripts/World/PhysicsUtil.cs.meta` 尚未 commit

## 階段

| 階段 | 狀態 | 完成標準 |
|---|---|---|
| 0 專案骨架 | 完成 | 空場景（天空、草地、跑道、繞圈鏡頭）能裝到 iPhone 執行 |
| 1 飛行原型 | 進行中（iPhone 驗收） | 在 iPhone 上起飛、繞場、降落 |
| 2–3 | 待規劃 | README 未定義；候選：危險機場 / 極端天氣挑戰（產品主軸）、中文字型（README 提到「之後的階段加入」） |
| 4 上架 | 未開始 | 購買 Apple Developer Program、TestFlight / App Store（README 提到） |

## 階段 1 iPhone 驗收清單

- [ ] 開啟後飛機停在跑道頭，HUD、油門條、按鈕正常，約 60 FPS
- [ ] 油門加速、螺旋槳轉速變化；搖桿左右可地面轉向
- [ ] 55–60 kt 拉起離地，顯示 TAKEOFF
- [ ] 空中滾轉、俯仰方向直覺（往下拉 = 機頭上仰）
- [ ] 失速顯示 STALL，放鬆可改出
- [ ] VIEW 切換第三人稱 / 機頭視角
- [ ] TILT 操控與 CENTER 重設
- [ ] 繞場落地，顯示評分 / FPM / LANDED 與接地資訊
- [ ] APPROACH 練進場；撞地顯示墜毀，RESET 可重來

## 每次改動的流程

1. Unity Editor 試飛（Play）→ Console 無紅字
2. commit 程式與新產生的 `.meta`
3. 關閉 Editor → `./scripts/build_ios.sh` → Xcode 選 iPhone → Run
4. 實機測試，記錄手感、FPS、Xcode Console 錯誤
5. 修正問題 → 回到 1；驗收清單全部通過後合併到 `main`

## 待辦

- [ ] 提交目前未 commit 的 `.meta` 與 ProjectSettings 變更（先確認 ProjectSettings 變更是否必要）
- [ ] 完成階段 1 驗收並合併 `stage1/flight-prototype` → `main`
- [ ] 規劃階段 2 內容
