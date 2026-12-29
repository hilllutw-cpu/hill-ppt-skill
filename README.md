# Hill 簡報風格系統

跨平台簡報風格定義與樣本（Muse / Claude / AGY / Copilot 皆可依 YAML 生成）。

## 包內容（與 repo 實際內容一致）
- `skills/hill-presentation/SKILL.md`：簡報製作技能與把關流程
- `skills/hill-presentation/references/styles/`：22 套風格 YAML（E綠、E+、01/03/05/07/08/13/16/20/21/22/23/26/28/29、31–36），每套主題不寫死
- `assets/gallery/`：22 套我方封面／核心／收束共 66 張樣本（原作僅來源連結、不複製）
- `menu/HTML_Style-Menu_Rebuild-Batch1_20261228_Ver42.html`＋`menu/assets/`（81 張圖，SVG 包裝內嵌 webp）：風格菜單本體 Ver42（22 卡），2026-12-28 入 repo。單檔版 7.1MB 超過推送上限，repo 版內容與單檔 Ver42 相同、103 張內嵌圖外置去重為 81 檔（connector 不收二進位，改 SVG 包裝內嵌原 webp 位元）；開啟需整包 `menu/` 資料夾（clone／下載）或 GitHub Pages，單檔原版仍是可攜版。**注意：內嵌 15 張 lanshu 原圖供對照，授權未明，僅供內部對照、勿再散布**；三段複審把關 8.5／專業 8.1／敵對 7.6，敵對未過、未宣稱過關，依現況使用
- `menu/DOC_Menu-Ver42_Fix_20261228_Ver1.md`：Ver42 修正報告（含未過狀態與殘留）

## 誠實邊界
- 31 手繪技術已對 codex-ppt 原作 preview 拆解（YAML v5.1，插圖預設 AI 生圖）；32–36 真原圖待補，YAML 依我方卡面定義，補原圖後重驗。
- 樣本為我方作品，非原作；原作來源見各 YAML source 欄。
- 菜單 Ver42 匯出（brief/YAML 檔頭）授權揭露不完整、lightbox 圖說缺來源/授權，為已知殘留。

## 核心規則
1. 繁體中文、結論先行；先給判斷理由再給選項。
2. 新主題：分析→建議風格→呈現菜單→示意→裁決格式（原生PPT／HTML仿PPT／純HTML）。
3. PPT 文字數字表格原生可編輯，僅背景插圖可為圖片。
4. 無假圖表；未知值不以長度編碼；來源分級標示。
5. 專家檢驗三段式（把關／專業評審／敵對評審），最多三輪達 80。
