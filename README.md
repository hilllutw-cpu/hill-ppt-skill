# Hill 簡報風格系統 — 跨平台移轉說明

適用：Muse 主帳 / Claude / AGY (Antigravity) / Copilot 等 AI 平台。

## 風格示意

| 麥肯錫 | 復古扁平插畫 |
|---|---|
| ![麥肯錫](assets/mckinsey.jpg) | ![復古扁平](assets/retro-flat.jpg) |

| 手繪技術解釋 | 手繪白板 |
|---|---|
| ![手繪技術](assets/handdrawn-tech.jpg) | ![白板](assets/whiteboard.jpg) |

| 科學答辯（草案） | 教學課件（草案） |
|---|---|
| ![科學答辯](assets/scientific-defense.jpg) | ![教學課件](assets/teaching.jpg) |

## 包內容
- custom-skills/presentation_delivery_gate：五關把關流程（11步/G1-G7）
- custom-skills/dynamic-html-ppt：動態 HTML 範本
- DOC_*_Menu-Preset：風格預設（手繪技術31/白板32/復古33/麥肯錫34/科學答辯/教學課件草案）
- HTML_Style-Menu_Ver3：32 風格菜單（離線可開）
- Handwritten-Fonts：清松手寫體1（手繪技術主字）、貓啃什錦黑（白板主字），皆 OFL

## 核心規則（貼到新平台的系統提示/專案指示）
1. 繁體中文、結論先行；Hill 決策，AI 先給判斷理由再給選項。
2. 新主題：分析主題→建議風格→呈現菜單→示意建議→Hill 裁決格式（原生PPT/HTML仿PPT/純HTML捲動）。
3. PPT 可編輯是要件：文字數字表格原生文字框，只有背景插圖可為圖片；圖片式生圖僅探索風格。
4. 風格有疑問：先原始方式生圖看細節，再原生 PPT 仿效驗證皮骨分離。
5. 封面耳目一新、節奏封面強中段克制結論最強，禁止中段先高潮。
6. 無假圖表；比例編碼須精確或標示意；來源分級（官方/第三方待確認）；狀態圖示語意正確（空框不用綠勾）。
7. 專家檢驗：三專家（內容/視覺/實用），報告附具體對策+驗證+防呆條文；第二次不過，第三次專家親手示範修改交卷；最多三次達80分。
8. 動態 HTML：js-anim 防護（JS失效不空白）、數字預設正確值、零外部字型、換皮跑前風格語彙 grep。
9. 溫暖手工風已拋棄，不推薦。
10. 檔案命名：PPT_<Topic>_<Style-Formal/Sample>_YYYYMMDD_Ver<N>.pptx；HTML 同理；DOC_<Topic>_<Type>_YYYYMMDD_Ver<N>.md

## 各平台放法
- Muse：custom-skills 放 ~/workspace/custom-skills/，其餘放 your_files/，規則貼 MEMORY/SOUL。
- Claude：專案知識庫上傳預設 MD+菜單 HTML，規則貼專案指示。
- AGY/Copilot：repo 內建 docs/ 放預設 MD，規則貼 AGENTS.md / muse-instructions。
