# PolyU Course Site

English | [繁體中文（香港）](README.zh-HK.md) | [简体中文](README.zh-CN.md)

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Unofficial](https://img.shields.io/badge/Unofficial-PolyU%20Student%20Tool-A02337?style=flat-square)
![Output](https://img.shields.io/badge/Output-Single--file%20HTML-2F2FE4?style=flat-square)
![Bilingual](https://img.shields.io/badge/Bilingual-EN%20%7C%20繁體-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

> **Disclaimer**: Unofficial community AI agent skill built for students at The Hong Kong Polytechnic University (PolyU). Not affiliated with, sponsored by, or endorsed by PolyU.

**PolyU Course Site** is an AI agent skill for students at **The Hong Kong Polytechnic University (PolyU)** that turns lecturers' course syllabi, teaching schedules, assignment briefs, and Week-1 lecture PDFs into **scannable, key-point-highlighted, bilingual (EN / 港式繁體) single-file HTML webpages** — easier to browse and revisit than dense raw documents. Compatible with Claude Code, Codex, and Antigravity.

Released under the [MIT License](LICENSE).

## What It Does

- Converts any PolyU course folder (syllabus, teaching schedule, group/individual assignment guidelines) into a calm **single-file HTML webpage** — Apple-inspired layout with a PolyU-inspired accent palette, an `EN | 繁` toggle, and a flat, readable weekly timetable.
- **Fidelity-first**: it never adds, drops, or rewrites substantive information (dates, weights, deadlines, or policies). When two source documents conflict, both values are displayed alongside their sources rather than silently merged.
- Optional **Tencent Docs sync** for PolyU course folders (for a shareable online copy), plus a **grades-overview** page pattern.

## Requirements

- None at runtime — the output is a self-contained HTML file. The skill itself follows the [Agent Skills](https://agents.md) format.
- Optional: Tencent Docs sync uses the separate `tencent-docs` skill and `mcporter`; Feishu upload uses `lark-cli`.

## Install

```bash
git clone https://github.com/IcarusYe12138/polyu-course-site.git
# Symlink or copy into your agent's skills directory, e.g. ~/.agents/skills/polyu-course-site
```

## Usage

Point your AI coding agent at a course folder and specify which pages you want (teaching schedule, syllabus overview, group/individual assignment brief, or grades overview). It applies the design tokens in [`references/design-system.md`](references/design-system.md) and enforces the strict fidelity rules in [`SKILL.md`](SKILL.md).

## Delivery & Sync — Local-First

- **Default = local.** The output is a single self-contained `.html` file; hand over the file path.
- **Sync is your call.** Upload to Tencent Docs ([`references/tencent-docs-sync.md`](references/tencent-docs-sync.md)), Feishu (Lark), or Notion only when you explicitly request online hosting or sharing.
- **Static hosting.** Deploy the single file to Vercel or Cloudflare Pages whenever you want a shareable URL.

Details: [`references/delivery-sync.md`](references/delivery-sync.md).

## Frequently Asked Questions

**Is this an official Hong Kong Polytechnic University (PolyU) tool?**  
No. It is an unofficial, student-built open-source AI agent skill. "PolyU" and its red accent palette are referenced solely to fit a student course workflow.

**Why turn a syllabus or assignment brief into an HTML webpage?**  
Long PDFs and Word documents bury key deadlines, grading weights, and submission rules. This skill restructures them into a clear, mobile-friendly single-file webpage with bilingual toggle (`EN | 繁`) so you can check critical details quickly throughout the semester.

**Will the AI alter or invent deadlines or grading criteria?**  
No. Fidelity is a hard rule: dates, weights, and policies are preserved verbatim, and conflicting sources are flagged side by side for you to verify with your lecturer.

**Can non-PolyU students use it?**  
Yes. The single-file bilingual HTML design system works for any university course; only the optional Tencent Docs sync flow and colour tokens are tailored to PolyU.

## Repository Layout

```text
SKILL.md                          # fidelity rules, page patterns, output checklist
references/design-system.md       # CSS tokens + component conventions
references/tencent-docs-sync.md   # PolyU-specific Tencent Docs sync flow
references/delivery-sync.md       # local-first delivery & sync policy
```

## Credits

Layout and design tokens are original. This project is unofficial and not endorsed by The Hong Kong Polytechnic University.

## Related AI Agent Skills

| Repository | Purpose |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | Universal Material 3 Expressive preview HUD, in-browser visual editor, 15-locale/RTL UI, and vector PDF exporter for HTML decks |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | Bundled PR & corporate communications suite with Guardian-style English register and EN/ZH anti-AI polish |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | Prebuilt XeLaTeX CV/resume templates and agent-driven workflow to shape, page-fit, and compile PDFs |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | Zero-build trilingual (EN / 简中 / 繁中) personal portfolio static-site methodology for global + mainland-China reach |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | Single-file, zero-dependency HTML decision dashboards & research reports (Linear, Apple/Kimi, news-press skins) |
| [polyu-course-site](https://github.com/IcarusYe12138/polyu-course-site) | Unofficial PolyU student skill turning syllabi and assignment briefs into bilingual HTML course pages |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | Complete APA 7th edition citation, reference-list, hanging-indent, and APA 6→7 rules for academic writing |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | Export Codex CLI JSONL session logs into single-file bilingual HTML transcripts with redacted secrets |
