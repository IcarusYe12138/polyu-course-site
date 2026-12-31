# PolyU Course Site（理大課程網頁生成器）

[English](README.md) | 繁體中文（香港） | [简体中文](README.zh-CN.md)

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Unofficial](https://img.shields.io/badge/Unofficial-PolyU%20Student%20Tool-A6192E?style=flat-square)
![Output](https://img.shields.io/badge/Output-Single--file%20HTML-2F2FE4?style=flat-square)
![Bilingual](https://img.shields.io/badge/Bilingual-EN%20%7C%20%E7%B9%81%E9%AB%94-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

> **免責聲明**：本項目為香港理工大學（PolyU）學生自製之**非官方**開源 AI Agent Skill，與香港理工大學官方無任何隸屬、贊助或認可關係。

將課程大綱（Syllabus）、教學日程、作業要求（Assignment Brief）及 Week 1 講義 PDF 整理成**重點清晰、方便隨時查閱的雙語（EN / 港式繁體）單文件 HTML 課程網頁**。相較於直接翻閱冗長 PDF 或 Word 文件，網頁版更易於定位截止日期、評分佔比與提交細節；可保留於本地，亦支援按需同步至**騰訊文檔、飛書（Lark）、Notion、靜態託管（Vercel / Cloudflare Pages）或其他你偏好的同步方式**。支援 Claude Code、Codex、Antigravity 及其他相容 Agent Skills 的工具。

以 [MIT License](LICENSE) 發佈。

## 功能

- 將課程資料夾（課程大綱 / 教學日程 / 小組及個人作業要求）轉化為簡潔的**單文件自包含 HTML 網頁**——採 Apple 風格排版與理大紅色系靈感，內置 `EN | 繁` 切換。
- **內容保真優先**：絕不增刪或改寫實質資訊（日期、評核佔比、截止日期、課程政策）。若兩份官方文件存在矛盾，會同時列出並標明出處，絕不擅自合併。
- 支援按需同步至**騰訊文檔（Tencent Docs）**、**飛書（Feishu / Lark）**、**Notion**、靜態託管（Vercel / Cloudflare Pages）或其他你偏好的同步方式，並提供**成績總覽**頁面模式。

## 安裝

```bash
git clone https://github.com/IcarusYe12138/polyu-course-site.git
# 建立符號連結或複製至你的 skills 目錄，例如 ~/.agents/skills/polyu-course-site
```

## 用法

> **提示**：建議將此 Skill 連接至你的個人 Agent，每當收到新的課程大綱、日程調整、講義或作業要求時，讓它持續為你更新課程網頁。

指向你的課程資料夾並說明需要的頁面（教學日程、大綱重點、小組/個人作業指南或成績總覽），Skill 會套用 [`references/design-system.md`](references/design-system.md) 的設計令牌並遵守 [`SKILL.md`](SKILL.md) 的保真硬規則。

## 交付與同步（本地優先）

- **預設本地**：輸出為單文件自包含 `.html`（CSS/JS 內嵌，零外部依賴），在任何瀏覽器即可直接開啟。
- **按需同步**：由你決定是否上線分享，支援同步至**騰訊文檔**（[`references/tencent-docs-sync.md`](references/tencent-docs-sync.md)）、**飛書（Feishu / Lark）**、**Notion**、靜態託管（Vercel / Cloudflare Pages）或其他同步方式。

細節見 [`references/delivery-sync.md`](references/delivery-sync.md)。

## 常見問題

**這是香港理工大學（PolyU）官方工具嗎？**  
不是。此為學生自製的非官方開源工具，引用「PolyU」與校色僅用於匹配日常學習工作流。

**AI 會否改動截止日期或評分要求？**  
不會。保真為本 Skill 的硬規則；所有日期、權重與政策均忠實保留，遇衝突處會並列來源提醒核實。

**其他大學的學生可以使用嗎？**  
可以。單文件雙語 HTML 設計系統以及飛書、Notion、靜態託管流程適用於任何高校課程；僅配色與可選的騰訊文檔同步流程針對理大環境調整。

## 倉庫結構

```text
polyu-course-site/
├── SKILL.md                        # 保真硬規則、頁面模式、輸出清單
├── README.md                       # 英文說明
├── README.zh-HK.md                 # 香港繁體中文說明
├── README.zh-CN.md                 # 簡體中文說明
├── LICENSE                         # MIT License
└── references/
    ├── design-system.md            # CSS 令牌 + 組件約定
    ├── tencent-docs-sync.md        # 理大專屬騰訊文檔同步流程
    └── delivery-sync.md            # 本地優先交付與多平台同步策略
```

## 相關 AI Agent Skills

| 倉庫 | 用途 |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | 通用 Material 3 Expressive HTML 簡報預覽 HUD、可視化編輯器、15 語系/RTL 與矢量 PDF 匯出 |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | 企業傳播與公關寫作套件：持份者分析、8 類文體、衛報體例與中英去 AI 腔 |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | 預製 XeLaTeX 履歷範本與 Agent 工作流：迭代打磨、控頁數並匯出可投遞 PDF |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | 零建構三語（EN / 簡中 / 繁中）個人作品集靜態站方法論，兼顧海外與內地訪問 |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | 單文件零依賴 HTML 決策儀表板與調研報告（Linear、Apple/Kimi、報刊風格） |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | 完整 APA 第 7 版引用、參考文獻列表、懸掛縮排與 APA 6→7 規則 |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | 將 Codex CLI JSONL 會話匯出為雙語單文件 HTML 審計記錄（自動脫敏） |
