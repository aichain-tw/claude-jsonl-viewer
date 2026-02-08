# Claude JSONL Viewer - AIChain ContextVault

[![GitHub stars](https://img.shields.io/github/stars/aichain-tw/claude-jsonl-viewer?style=for-the-badge)](https://github.com/aichain-tw/claude-jsonl-viewer/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/aichain-tw/claude-jsonl-viewer?style=for-the-badge)](https://github.com/aichain-tw/claude-jsonl-viewer/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](./LICENSE)

English | [繁體中文](README.zh-TW.md)

A fast, local-first web app for browsing Claude Code JSONL conversations in a ChatGPT-like UI.

No backend. No upload. Your data stays on your machine.

## Screenshots

| Projects Sidebar | Chat Timeline |
| --- | --- |
| ![Projects Sidebar](docs/images/projects-sidebar.svg) | ![Chat Timeline](docs/images/chat-timeline.svg) |

> Place your real screenshots in `docs/images/` (you can replace these placeholder SVG files with `.png` or `.jpg` and update the links).

## Why this project

Claude Code conversations are stored as JSONL files under:

`~/.claude/projects/`

These logs are powerful but hard to read directly. This viewer turns them into an easy conversation experience with project grouping, timeline-style messages, and code-friendly rendering.

## Problems This Solves

- Raw JSONL is hard to scan during daily work.
- Long threads are difficult to navigate and review.
- Code-heavy responses are painful to read in plain logs.
- Main and subagent conversations are mixed and easy to lose.
- Many users do not want to upload internal logs to third-party services.

## How this project helps

- Converts logs into a ChatGPT-like timeline UI.
- Adds project grouping, subagent filters, and quick jumps.
- Improves code readability with copy/collapse/full-view tools.
- Keeps parsing local in your browser for privacy.

## Features

- Pure frontend (`index.html` + vanilla JavaScript + CSS)
- Local folder import via `showDirectoryPicker` (with `webkitdirectory` fallback)
- Project grouping + conversation list
- Subagent filter tabs: `Main`, `All`, `Subagent`
- Content search (title/project/message text)
- Enter-to-search flow + one-click clear search
- Chat-style message layout (`assistant` left, `user` right)
- Code block tools: copy, collapse/expand, full-screen modal
- Jump controls to first/last message
- Local custom conversation renaming (saved in `localStorage`)

## Quick Start

1. Download or clone this repository.
2. Open `index.html` in a Chromium-based browser.
3. Click the folder picker button (`選擇資料夾`) and choose your Claude JSONL root folder (usually `~/.claude/projects/`).
4. Click the import button (`載入對話`).
5. Select a conversation from the left panel and start browsing.

## Privacy

- Files are parsed in-browser only.
- No server-side processing.
- No external upload by this app.

## Browser Notes

- Best experience: Chromium-based browsers (Chrome, Edge, Brave).
- `showDirectoryPicker` may require secure contexts in some environments.
- If not available, the app automatically falls back to file input folder selection.

## Project Structure

Runtime files:

- `index.html`
- `app.js`
- `styles.css`
- `viewer-core.js`

## Suggested GitHub Metadata

- Description:
`ChatGPT-like viewer for Claude Code JSONL logs. Local-first, pure frontend, privacy-friendly.`
- Topics:
`claude-code`, `jsonl`, `chat-viewer`, `local-first`, `vanilla-js`, `frontend`

## Contributing

Issues and pull requests are welcome.

If you report a bug, include:

1. Browser name/version
2. Sample JSONL shape (anonymized)
3. Reproduction steps

## Roadmap Ideas

- Virtualized rendering for very large conversations
- More keyboard shortcuts
- Optional export of filtered conversations
- Theme presets

## Disclaimer

This project is an independent tool and is not affiliated with Anthropic.
