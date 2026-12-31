# PolyU Course Site（理大课程网页生成器）

[English](README.md) | [繁體中文（香港）](README.zh-HK.md) | 简体中文

![Format](https://img.shields.io/badge/Format-Agent%20Skill-2F2FE4?style=flat-square)
![Unofficial](https://img.shields.io/badge/Unofficial-PolyU%20Student%20Tool-A02337?style=flat-square)
![Output](https://img.shields.io/badge/Output-Single--file%20HTML-2F2FE4?style=flat-square)
![Bilingual](https://img.shields.io/badge/Bilingual-EN%20%7C%20繁體-2F2FE4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-2F2FE4?style=flat-square)

> **免责声明**：本项目为香港理工大学（PolyU）学生自制的**非官方**开源 AI Agent Skill，与香港理工大学官方无任何隶属、赞助或认可关系。

把老师发的课程大纲（Syllabus）、教学日程、作业要求及 Week-1 讲义 PDF 整理成**有重点、好读、方便随时查看的单文件双语（EN / 港式繁體）HTML 课程网页**——只做结构与强调，**不改内容本身**。支持 Claude Code、Codex 与 Antigravity。

基于 [MIT License](LICENSE) 发布。

## 功能

- 把课程文件夹（syllabus / 教学日程 / 作业说明）做成干净的**单文件 HTML 网页**——Apple 风格 + 理大配色灵感，`EN | 繁` 切换，扁平可读的周程表。
- **内容保真优先**：绝不增删改实质信息（日期、比重、政策）。多源冲突时两处都保留并标明来源，绝不擅自“统一”。
- 可选**腾讯文档同步**（保留可分享的线上副本），以及**成绩总览**页面模式。

## 安装

```bash
git clone https://github.com/IcarusYe12138/polyu-course-site.git
# 然后 symlink / 拷贝进你的 skill 目录，如 ~/.agents/skills/polyu-course-site
```

## 用法

指向课程文件夹并说要哪几页（教学日程、大纲、小组/个人作业、成绩总览）。skill 套用 [`references/design-system.md`](references/design-system.md) 的设计令牌，并遵守 [`SKILL.md`](SKILL.md) 的内容保真硬规则。

## 常见问题

**这是香港理工大学（PolyU）官方工具吗？**  
不是。这是学生自制的非官方开源 AI Agent Skill；引用 “PolyU” 和理大红仅用于匹配校园工作流。

**AI 会不会改动截止日期或评分标准？**  
不会。保真是硬规则，日期、权重与政策均按原文保留，遇多源冲突时并列展示并注明出处。

## 仓库结构

```text
SKILL.md                          # 保真硬规则、页面模式、输出清单
references/design-system.md       # CSS 令牌 + 组件约定
references/tencent-docs-sync.md   # 理大专属腾讯文档同步流程
references/delivery-sync.md       # 本地优先的交付与同步策略
```

## 致谢

布局与设计令牌均为原创。本项目为非官方作品，与香港理工大学无关。

## 相关 AI Agent Skills

| 仓库 | 用途 |
| --- | --- |
| [html-ppt-editor](https://github.com/IcarusYe12138/html-ppt-editor) | 通用 Material 3 Expressive HTML 演示预览 HUD、可视化编辑器、15 语系/RTL 与矢量 PDF 导出 |
| [corporate-writing-skills](https://github.com/IcarusYe12138/corporate-writing-skills) | 企业传播与公关写作套件：利益相关者分析、8 类文体、卫报体例与中英去 AI 腔 |
| [latex-cv](https://github.com/IcarusYe12138/latex-cv) | 预制 XeLaTeX 简历模板与 Agent 工作流：迭代打磨、控页数并交付可投递 PDF |
| [portfolio-site-kit](https://github.com/IcarusYe12138/portfolio-site-kit) | 零构建三语（EN / 简中 / 繁中）个人作品集静态站方法论，兼顾海外与内地可达 |
| [html-research-dashboard](https://github.com/IcarusYe12138/html-research-dashboard) | 单文件零依赖 HTML 决策仪表盘与调研报告（Linear、Apple/Kimi、报刊风） |
| [polyu-course-site](https://github.com/IcarusYe12138/polyu-course-site) | 非官方理大（PolyU）学生工具：将课程大纲与作业要求转为双语单文件 HTML 网页 |
| [apa7-citation](https://github.com/IcarusYe12138/apa7-citation) | 完整 APA 第 7 版引用、参考文献列表、悬挂缩进与 APA 6→7 规则 |
| [codex-transcript](https://github.com/IcarusYe12138/codex-transcript) | 将 Codex CLI JSONL 会话导出为双语单文件 HTML 审计记录（自动脱敏） |
