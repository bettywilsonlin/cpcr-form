# CHANGELOG

版本號對應 git tag。完整的變更理由與實作細節寫在 `index.html` 檔頭註解區塊，
本檔為摘要索引。

---

## 2026-11-29　對照表加註資訊室回覆（mockup 仍為 v5.8，未改）

- `ui_mapping_v5_8.html`：在相關列的備註欄加註資訊室的說明、醫師的回覆與目前狀態
  （定案／待確認／與本表不同），並新增第六節總表。
- 與 v5.8 不同的定案，**mockup 還沒有跟著改**：CPC 與 mRS 都要填；
  保留壓胸時 DBP、是否死亡、死亡日期時間、CPCR 時間；第三頁檢核提示的簡體字改正體。
- 還在確認：OHCA 到院時首次心律與有無脈搏（對照表 #30）；
  Utstein 分類要顯示在哪張報表與哪個查閱畫面（#40）。

## v5.8

- 新增 `AED/Monitor use`（是／否，僅 OHCA，輸出 `AED_MONITOR_USE`），位置在
  `Prehospital shockable rhythm` 之前。理由：到院前若未使用 AED／monitor，
  就不會產生「可不可電擊」這件事——舊設計缺本欄，這些個案被迫在 shockable 欄填「否」，
  統計時與真正判讀為 Nonshockable 者混在一起，低估 shockable 比例。
- 連動：`AED/Monitor use＝是` → 才顯示 `Prehospital shockable rhythm`；
  選「否」或未選 → 該列隱藏（保留值），輸出 `PREHOSP_SHOCKABLE` 寫 `null`。
- 新增 `E-P1-17`（AED/Monitor use 未填）；`E-P1-12` 改為只在 `AED/Monitor use＝是`
  時才要求填 `Prehospital shockable rhythm`。
- 檢核總數 57 → 58 條（阻擋 48、提示 10）。欄位總數 113 → 114。

## v5.7

- `sustained ROSC` 欄位加註小字「(ROSC＝恢復自主循環)」。
  縮寫不展開的話，填表者容易把「病人有循環」誤當成 ROSC——
  ECPR 病人的循環由 pump 供應，不算 ROSC，此欄應填「否」。
  這是 `W-SYS-02` 能被正確判讀的前提。

## v5.6

- 新增 `W-SYS-02`（跨頁一致性）：「宣布死亡＝否」＋「sustained ROSC＝否」
  ＋「使用 ECPR 未勾」→ 提示。這三欄的組合只有這一種不成立。
- 記錄了一個容易誤判的設計決策：**宣布死亡 與 sustained ROSC 兩欄不可合併**。
  非 ECPR 個案下兩者高度相關，但 ECPR 個案（死亡＝否、ROSC＝否、勾 ECPR）會分岔，
  合併會讓這一群個案無法被正確描述。
- 設為提示級而非阻擋級，是為了保留「持續 CPR 中直接轉院」這種罕見但真實的組合。
- `Prehospital shockable rhythm` 確定不因到院方式豁免必填，欄位下方加註
  「自行就醫者填到院第一筆」。此欄語意因而擴充，資料字典需一併註明。
- 檢核總數 56 → 57 條。

## v5.5

**必填擴充**——原本 21 條阻擋級檢核有 17 條集中在第三頁，第一頁 0 條、第二頁 4 條，
落差過大：發生機轉、OHCA/IHCA、兩個時間欄、mRS 等 Utstein 分析的骨幹欄位全部可以留空存檔。

- 第一頁新增 `E-P1-01`～`E-P1-16`，第二頁新增 `E-P2-05`～`E-P2-14`。
- `Cardiac arrest cause` 由「死亡時必填」改為一律必填。
- 檢核總數 29 → 56 條（阻擋 47、提示 9）。空白表單一次跳 14 條阻擋。

**控件變更**

- `sustained ROSC`：checkbox → radio（是／否）。checkbox 無法區分
  「醫師判斷為否」與「還沒填」，不改就無法設必填。「使用 ECPR」語意獨立，維持 checkbox。
  輸出 `SUSTAINED_ROSC` 由 `CB()` 改 `YN()`，值域仍為 `Y` / `N` / `null`。

**兩個刻意的必填豁免**（避免要求填不可能存在的資料）

- `EMT Arrived Time`：到院方式＝「自行就醫」時免填（沒有 EMS 到場這件事）。
- `Cardiac arrest time` 的時間欄：勾「時間不確定」時只驗日期。

**邏輯修正**

- `E-P3-15` 的比對字串誤用了簡體寫法的「異常」（U+5F02 U+5E38），
  與 HTML 的 value（U+7570 U+5E38）不符 → **該條檢核從未觸發過**。
- 對照表匯出 CSV 時雙重轉義：含逗號的自由文字會被包成三層引號。
- `W-P3-02` 的 selector 指向不存在的 `select` 元素 → 點該列只跳頁不捲動。
- `openForm()` 換病人時完全不重置表單，且三個狀態旗標不歸零
  → **前一位病人的值會被寫進新病歷**。新增 `resetForm()`。
- 「到 ER 前 Initial EtCO2」選「未紀錄」時數值欄仍可填，填了卻被輸出閘門寫成 `null`
  → 改為清空並反灰鎖定。
- `validate()` 與 `showErrorBox()` 內的中文原為 `\uXXXX` 逃脫碼（840 個），
  導致檢核規則無法閱讀 → 全部還原為明文。

## v5.4

- 存檔檢核改寫：`validate()` 回傳問題清單（`code` / `field` / `msg` / `sel`），
  不再是 true/false。
- 新增除錯視窗取代 `alert()`：阻擋級與提示級分區列表，每列可點擊跳轉並閃黃底標示；
  只有提示級時才出現「仍要存檔」。
- 建立錯誤代碼規則 `<E|W>-<P1|P2|P3|SYS>-<序號>`。

## v5.3

- 到院時 GCS：OHCA 自動帶入的 E1V1M1 在改選 IHCA 時會清空
  （舊版殘留成 GCS=3 且檢核抓不到）。
- 宣告死亡＝是時，`SUSTAINED_ROSC` / `ECPR_USED` 改輸出 `null`
  （舊版輸出 `N`，無法與醫師主動回答的 `N` 區分）。
- TTM 改為只有「死亡：是 → 否」的轉換才清空。

## v5.2

- 第二頁「宣布死亡＝是」時的連動鎖定：sustained ROSC、使用 ECPR、
  ROSC 後 vital signs、能否遵從指令 → 清空反灰、輸出 `null`；
  TTM → 自動帶「否／病人死亡」並鎖定（保留此資訊）。
- 刻意不鎖：到 ER 後 initial EtCO2（急救當下量測值，死亡個案的預後指標）、
  No / Low flow time（自動計算）。

## v5.1

- 「日常生活功能 (mRS)」由第二頁移至第一頁。
- 輸出欄 `MRS_BASELINE` 分組隨之改為「第一頁」。

## v5.0

- 新增第三頁「外傷」模組（MIST、XABCDE、eFAST、處置、診斷、去向），共 62 欄。
