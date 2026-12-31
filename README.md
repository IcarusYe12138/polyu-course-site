# PolyU Course Site

English | [繁體中文（香港）](README.zh-HK.md) | [简体中文](README.zh-CN.md)

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Unofficial](https://img.shields.io/badge/Unofficial-PolyU%20Student%20Tool-A6192E?style=flat-square)
![Output](https://img.shields.io/badge/Output-Single--file%20HTML-2F2FE4?style=flat-square)
![Bilingual](https://img.shields.io/badge/Bilingual-EN%20%7C%20%E7%B9%81%E9%AB%94-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

> **Disclaimer**: Unofficial community AI agent skill built for students at The Hong Kong Polytechnic University (PolyU). Not affiliated with, sponsored by, or endorsed by PolyU.

**PolyU Course Site** is an AI agent skill for students at **The Hong Kong Polytechnic University (PolyU)** that turns lecturers' course syllabuses, teaching schedules, assignment briefs, and Week 1 lecture PDFs into **self-contained, single-file HTML webpages** — well-structured, clearly highlighted, and bilingual (English / Hong Kong Traditional Chinese) so they are easier to browse and revisit than dense raw documents. Each page can stay local or be synced optionally to **Tencent Docs, Feishu (Lark), Notion, static hosting (Vercel / Cloudflare Pages), or other platforms**. It works with Claude Code, Codex, Antigravity, and other Agent Skills-compatible tools.

Released under the [MIT License](LICENSE).

## What It Does

- Converts any PolyU course folder (syllabus, teaching schedule, group and individual assignment briefs) into a calm, **self-contained single-file HTML webpage** — an Apple-style layout with a PolyU red accent palette, an `EN | 繁` language toggle, and a clean weekly timetable (when present in the source files).
- **Fidelity-first**: it never adds, drops, or rewrites substantive information (dates, assessment weightings, deadlines, or policies). When two source documents conflict, both values are displayed alongside their sources rather than silently merged.
- Optional sync to **Tencent Docs**, **Feishu (Lark)**, **Notion**, static hosting (**Vercel / Cloudflare Pages**), or other workflows you prefer — plus a **grades-overview** page pattern.

## Requirements

- None at runtime — the output is a self-contained single-file `.html` webpage with inline CSS and JavaScript. The skill itself follows the [Agent Skills](https://agentskills.io) format.
- Optional sync tools: **Tencent Docs** uses a separately installed `tencent-docs` skill (`mcporter`); **Feishu / Lark Drive** uses `lark-cli`; other targets can use your own CLI/MCP tools or manual file upload.

## Install

```bash
git clone https://github.com/IcarusYe12138/polyu-course-site.git
# Symlink or copy into your agent's skills directory, e.g. ~/.agents/skills/polyu-course-site
```

## Usage

> **Tip**: Connect this skill to your personal AI agent so it can continuously update your course webpage whenever you receive new syllabuses, schedule changes, lecture notes, or assignment briefs.

Point your AI coding agent at a course folder and specify which pages you want (teaching schedule, syllabus overview, group or individual assignment brief, or grades overview). It applies the design tokens in [`references/design-system.md`](references/design-system.md) and enforces the strict fidelity rules in [`SKILL.md`](SKILL.md).

## Delivery & Sync — Local-First

- **Default = local.** The output is a single self-contained `.html` file saved locally that opens directly in any browser.
- **Sync is your call.** When you want an online copy for sharing or cross-device viewing, it supports **Tencent Docs** ([`references/tencent-docs-sync.md`](references/tencent-docs-sync.md)), **Feishu (Lark)**, **Notion**, static hosting (**Vercel / Cloudflare Pages**), or any other sync method you prefer.

Details: [`references/delivery-sync.md`](references/delivery-sync.md).

## Frequently Asked Questions

**Is this an official Hong Kong Polytechnic University (PolyU) tool?**  
No. It is an unofficial, student-built open-source AI agent skill. "PolyU" and its red accent palette are referenced solely to fit a student course workflow.

**Why turn a syllabus or assignment brief into a single-file HTML webpage?**  
Long PDFs and Word documents bury key deadlines, assessment weightings, and submission rules. This skill restructures them into a clear, mobile-friendly single-file HTML webpage with a bilingual toggle (`EN | 繁`) so you can check critical details quickly throughout the semester — offline or synced to Tencent Docs, Feishu, or another platform.

**Will the AI alter or invent deadlines or assessment criteria?**  
No. Fidelity is a hard rule: dates, assessment weightings, deadlines, and policies are preserved without invention or rewriting, and conflicting sources are flagged side by side for you to verify with your lecturer.

**Can non-PolyU students use it?**  
Yes. The single-file bilingual HTML design system — along with Feishu, Notion, and static-hosting workflows — works for any university course. Only the colour tokens and optional Tencent Docs sync flow are tailored to PolyU.

## Repository Layout

```text
polyu-course-site/
├── SKILL.md                        # fidelity rules, page patterns, output checklist
├── README.md                       # English overview
├── README.zh-HK.md                 # Hong Kong Traditional Chinese overview
├── README.zh-CN.md                 # Simplified Chinese overview
├── LICENSE                         # MIT License
└── references/
    ├── design-system.md            # CSS tokens + component conventions
    ├── tencent-docs-sync.md        # PolyU-specific Tencent Docs sync flow
    └── delivery-sync.md            # local-first delivery & multi-platform sync policy
```

## Credits

Layout and design tokens are original. PolyU is not affiliated with this project.

## Related AI Agent Skills

| Repository | Purpose |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | Universal Material 3 Expressive preview HUD, in-browser visual editor, 15-locale/RTL UI, and vector PDF exporter for HTML decks |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | Bundled PR & corporate communications suite with Guardian-style English register and EN/ZH anti-AI polish |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | Prebuilt XeLaTeX CV/resume templates and agent-driven workflow to shape, page-fit, and compile PDFs |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | Zero-build trilingual (EN / ZH-CN / ZH-HK) personal portfolio static-site methodology for global + mainland-China reach |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | Single-file, zero-dependency HTML decision dashboards & research reports (Linear, Apple/Kimi, news-press skins) |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | Complete APA 7th edition citation, reference-list, hanging-indent, and APA 6→7 rules for academic writing |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | Export Codex CLI JSONL session logs into single-file bilingual HTML transcripts with redacted secrets |
