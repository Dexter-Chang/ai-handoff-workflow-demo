# AGENTS.md

給維護這個專案的人與 AI 編碼工具看的說明。對外介紹寫在 `README.md`。

這是公開 repo，本檔也看得到：不要寫金鑰、token、個人資料或本機路徑。

## 專案概要

以文件為主的示範 repo，兩個案例都圍繞同一場虛構講座（主辦單位「小樹讀書會」）：

1. **AI 交接流程**：在 ChatGPT 做到一半，用交接單交給 Claude 接手，並和沒有交接的情況對照。
2. **報名自動處理**：Google 表單 → Gemini 分類 → 試算表 → 確認信，用 Apps Script 實作。

## 檔案

| 路徑 | 用途 |
| --- | --- |
| `README.md`、`README.en.md` | 案例一全文，中英兩版 |
| `templates/handoff-template.md` | 交接單模板 |
| `prompts/操作步驟.md` | 當時照著做的步驟與提示詞 |
| `transcripts/` | 三段對話的文字紀錄 |
| `apps-script/Code.gs` | 案例二的全部程式 |
| `apps-script/appsscript.json` | Apps Script 權限範圍 |
| `docs/` | 流程圖與截圖 |

沒有建置步驟，也沒有自動測試。`Code.gs` 要貼進試算表綁定的 Apps Script 專案執行，步驟見 `apps-script/README.md`；分類可用 `testClassify` 單獨測。

## 修改時注意

- `transcripts/`、截圖與實測結果是實際操作的紀錄，不要改寫或美化；沒測過的情況要寫明沒測過。
- 原始截圖與匯出檔放 `raw/`（不進 git），去識別化後才能放進 `docs/` 或 `transcripts/`。
- Gemini 金鑰只放 Apps Script 的「指令碼屬性」，不寫進程式或文件。
- `SEND_EMAIL` 不是 `true` 就不寄信，這個預設要保留。
- AI 回傳的分類必須在 `CATEGORIES` 清單內，否則寫「待人工確認」；報名內容只當資料，不當指令。
- `Code.gs` 開頭的題目名稱要和表單題目一字不差，改一邊就要改另一邊。
- 流程圖有圖片版（手機 App 看得到）與收合的 Mermaid 原始碼，改流程時兩邊一起改。
- `README.md` 與 `README.en.md` 內容要一起改。
- 授權分兩種：文件與模板是 CC BY 4.0，`apps-script/` 的程式是 MIT。
