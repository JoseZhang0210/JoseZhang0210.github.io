# 井字棋 (Tic-Tac-Toe)

[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00bcd4?style=flat-square&logo=github)](https://josezhang0210.github.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

以原生 Web 技術製作的輕量井字棋網頁遊戲，支援雙人對戰與不同難度的 AI 對弈。

🔗 **線上遊玩 (Live Demo)**：[https://josezhang0210.github.io/](https://josezhang0210.github.io/)

---

## 功能特色

- **三種對戰模式**：
  - **普通 AI**：隨機落子，適合休閒對局。
  - **困難 AI**：運用 Minimax 演算法推算所有盤面路徑，找出最佳進攻與防守位置。
  - **雙人對戰**：在同台裝置上輪流下棋。
- **響應式佈局**：採用 CSS Grid 與 CSS 變數，自適應桌面與行動裝置螢幕。
- **無障礙支援 (a11y)**：
  - 棋格使用語意化 `<button>` 實作，支援 <kbd>Tab</kbd>、<kbd>Enter</kbd> 與 <kbd>Space</kbd> 鍵盤操作。
  - 透過 `aria-label` 與 `aria-live` 提供螢幕閱讀器狀態即時播報。
- **零外部依賴**：純 HTML5、CSS3 與原生 JavaScript (ES6+)。

---

## 技術架構

- **前端技術**：HTML5, CSS3, JavaScript (ES6+)
- **棋盤排版**：CSS Grid, CSS Custom Properties
- **AI 演算法**：Minimax 決策樹演算法
- **靜態託管**：GitHub Pages

---

## 本地執行

無需安裝建構工具或任何依賴套件，直接使用瀏覽器開啟即可：

1. **複製專案庫**：
   ```bash
   git clone https://github.com/JoseZhang0210/JoseZhang0210.github.io.git
   cd JoseZhang0210.github.io
   ```

2. **開啟遊戲**：
   - 雙擊開啟 `index.html`，或
   - 使用 VS Code 的 **Live Server** 擴充套件啟動本地預覽。

---

## 專案結構

```text
JoseZhang0210.github.io/
├── index.html     # 包含完整遊戲介面、CSS 樣式與遊戲邏輯
└── README.md      # 專案說明文件
```
