# Claude JSONL Viewer - AIChain ContextVault

[![GitHub stars](https://img.shields.io/github/stars/aichain-tw/claude-jsonl-viewer?style=for-the-badge)](https://github.com/aichain-tw/claude-jsonl-viewer/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/aichain-tw/claude-jsonl-viewer?style=for-the-badge)](https://github.com/aichain-tw/claude-jsonl-viewer/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](./LICENSE)

[English](README.md) | 繁體中文

一個快速、在地優先（local-first）的 Claude Code JSONL 對話瀏覽器，提供類似 ChatGPT 的閱讀體驗。

無後端、無上傳，資料只留在你的電腦。

## 截圖

| 專案側欄 | 對話時間軸 |
| --- | --- |
| ![專案側欄](docs/images/projects-sidebar.svg) | ![對話時間軸](docs/images/chat-timeline.svg) |

> 你可以把真實截圖放在 `docs/images/`，直接覆蓋這兩個 placeholder SVG，或改成 `.png` / `.jpg` 並更新路徑。

## 為什麼做這個工具

Claude Code 對話會以 JSONL 存在：

`~/.claude/projects/`

原始 JSONL 雖然完整，但不易閱讀。這個工具把它轉成可讀性更高的介面，包含專案分組、時間軸訊息與友善的程式碼顯示。

## 這個工具解決的痛點

- 原始 JSONL 在日常排查時很難快速閱讀。
- 對話很長時，不容易快速定位重點。
- 含大量程式碼的回覆在純文字中可讀性差。
- 主對話與 subagent 對話混在一起，容易看漏。
- 許多團隊不希望把內部對話上傳到第三方服務。

## 這個工具如何改善

- 把原始紀錄轉成類 ChatGPT 的時間軸介面。
- 提供專案分組、subagent 篩選與快速跳轉。
- 程式碼區塊支援複製、收合與全螢幕檢視。
- 全程在瀏覽器本機解析，兼顧隱私。

## 功能特色

- 純前端（`index.html` + vanilla JavaScript + CSS）
- 本地資料夾匯入（`showDirectoryPicker`，含 `webkitdirectory` fallback）
- 專案分組與對話清單
- Subagent 篩選：`主對話` / `全部` / `Subagent`
- 內容搜尋（標題/專案/訊息內文）
- Enter 觸發搜尋 + 一鍵清除搜尋
- 訊息排版：`assistant` 在左、`user` 在右
- 程式碼區塊功能：複製、展開/收合、全螢幕檢視
- 一鍵跳到第一則/最後一則訊息
- 對話自訂命名（儲存在 `localStorage`）

## 快速開始

1. 下載或 clone 這個專案。
2. 用 Chromium 系列瀏覽器開啟 `index.html`。
3. 點 `選擇資料夾`，選擇 Claude JSONL 根目錄（通常是 `~/.claude/projects/`）。
4. 點 `載入對話`。
5. 在左側選對話，右側即可瀏覽內容。

## 隱私說明

- 所有檔案都在瀏覽器本機解析。
- 沒有伺服器端處理。
- 這個工具不會主動把資料上傳到外部。

## 瀏覽器注意事項

- 建議使用 Chromium 系列瀏覽器（Chrome、Edge、Brave）。
- 某些環境下 `showDirectoryPicker` 可能需要 secure context。
- 若不可用，系統會自動 fallback 到資料夾檔案輸入模式。

## 專案結構

執行必要檔案：

- `index.html`
- `app.js`
- `styles.css`
- `viewer-core.js`

## 建議的 GitHub 設定

- Description：
`ChatGPT-like viewer for Claude Code JSONL logs. Local-first, pure frontend, privacy-friendly.`
- Topics：
`claude-code`, `jsonl`, `chat-viewer`, `local-first`, `vanilla-js`, `frontend`

## 貢獻

歡迎提 Issue 與 PR。

若要回報 bug，建議提供：

1. 瀏覽器名稱與版本
2. 匿名化的 JSONL 資料形狀
3. 重現步驟

## 路線圖

- 超大對話的虛擬化渲染
- 更多鍵盤快捷鍵
- 匯出篩選後對話
- 主題樣式預設

## 聲明

本專案為獨立工具，與 Anthropic 無官方關聯。
