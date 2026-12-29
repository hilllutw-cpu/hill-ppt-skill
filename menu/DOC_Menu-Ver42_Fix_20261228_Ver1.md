# 菜單 Ver42 修正報告（本地試作、未送檢、不推送）

自評 8.3/10（試作未送檢，不宣稱過關）。2026-12-28 Hill 核准照合併五項執行第 3–5 項與 P2，完成送 CPH 三段複審，不推送 GitHub。第 1、2 項（toYaml parser 22/22、applyFilter 兩趟＋奇偶列）沿用 Ver41 已驗證邏輯，未改動。

檔案：`HTML_Style-Menu_Rebuild-Batch1_20261228_Ver42.html`，7,109,442 bytes，SHA-256 `8e355b7cb372ed518fbd11123032eb4b78aa01839c4d6ba9c33ca878cc6d70a4`。

## 修了什麼
3. ≤900px 搜尋＋計數＋清除常駐導覽第一列：chips 包入 `.chiprow`（桌機 `display:contents` 不變版面；≤900px 第二列橫捲），搜尋/計數/清除以 order 置第一列；「全部收合」移入 chiprow 末端避免 390px 導覽變三列。
4. `#compare{scroll-margin-top:140px}`，≤900px 為 145px，捲動定位不被 sticky 導覽遮住。
5. 來源深連結/授權揭露：15 張 lanshu 原始範例圖說連結由站根改深連結至 repo 模板檔（`github.com/cclank/lanshu-html-ppt-templates/blob/main/assets/templates/<id>.html`，連結文字含檔名），圖說與 data-src-note 加「授權未明、僅內部對照」；頁首誠實殘留列明 repo NOTICE 授權狀態（01–20 原始檔不在 MIT 範圍、21–30 授權未單獨聲明）、深連結未逐一實開驗證、codex-ppt 僅 repo 連結、32–36 原圖待補、36 對應未確認、快照擷取 2026-12-23、菜單本體不在 repo。
P2. `copyText` 整體加 try/catch（同步 throw 也誠實回報失敗）；下載 toast 改「已觸發下載 YAML 快照（含未送檢警告）」。
版號同步 Ver42：title/h1/頁首/brief/YAML 快照警告（歷史敘述保留 Ver41 兩處）。

## 證據（實跑，非只查程式碼）
- 三尺寸 1920/820/390 + resize（verify42-summary.json、shot-*.png）：JS 錯誤 0；複合搜尋交集正確；展開不捲動 delta 0；篩掉清除恢復展開、手動收合不恢復；加入比較不捲動；alt 103/103；機讀 15/2/5；brief/YAML 警告 22/22；複製 reject/execCommand false 誠實失敗。
- 第 3–5 項+P2 專屬（verify42-extra.json）：820/390 搜尋/計數/清除同列（firstRowSameTop true）、搜尋與清除完整可見、文件無橫向溢出；導覽高 1920:117 / 820:130 / 390:115；比較表跳轉後 top 140/145/145 ≥ sticky 導覽底 117/130/115（cmpClearsNav true）；下載 toast 為「已觸發下載…」；clipboard 同步 throw 回失敗 toast 無例外；來源連結 21 條中深連結 15、站根 0、授權揭露圖說 15。
- 迴歸：第 1 項 YAML 複製 22 份 PyYAML parser 全過且 id 相符（verify42-yaml.json，22/22）；第 2 項奇數列（深色 5 張、末張展開 gapAbove 16/15/16）/偶數列（2 張）/清除恢復（22 張）三尺寸通過。

## 三個問題自審（已修/揭露）
1. 初版 390px 導覽三列高 167px 壓縮閱讀——已修：全部收合移入 chiprow，導覽降至 115px，scroll-margin 同步調為 145px 並量測確認。
2. 深連結指向 repo 模板檔路徑（依本地 reference clone 結構），未逐一實開驗證——頁首明標殘留，請 CPH 複審抽驗；不宣稱已驗證。
3. 頁首狀態段落仍是文字牆、專業/敵對層級問題（Ver40 7.7/7.8）未在本批範圍——本版只修合併五項阻擋與 P2，不宣稱整體過關。

## 把關狀態
菜單骨架沿用 E綠批次一（未換骨架）；三問題修正如上；多尺寸截圖實看 820/390；專家複評＝送 CPH 三段複審（把關/專業/敵對各 ≥8 且無 P0 才過，須實跑）；未推送 GitHub；未過複審不宣稱過關。
