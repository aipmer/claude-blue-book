# 《Claude 实战蓝皮书：可编程工程原语、画布协同与复杂系统重构指南》

![Claude 蓝皮书](./images/claude_cover.jpg)

[在线沉浸阅读 (book.pmer.cn/claude/)](https://book.pmer.cn/claude/) | [下载中文版 PDF](./claude_blue_book_zh.pdf) | [Download English PDF](./claude_blue_book_en.pdf) | [AI 协作规则生成器](https://book.pmer.cn/generator) | [English Version](#english-version)

> **版本 v1.0.0 · 更新于 2026年12月29日**
> 聚焦需求沟通、方案规划、系统架构与高质量前端，深入 Claude 5.5 / Fable 5.2 与 Claude Code 五大原语（CLAUDE.md、Skills、Hooks、Subagents、MCP）、Whiteboards、/design 画板与 /ship 自动合并。
>
> 本指南为 [pmer.cn](https://pmer.cn) 主理人 Hunk Wu（[@ai_pmer](https://x.com/ai_pmer)）独立编写的开源工程实战手册，非官方出版物。

---

## 全书章节目录（中文）

- [Ch.01 从对话编程到可编程工程平台：Claude 5.5 体系与全景心智](./claude/ch01_programmable_platform.md)
- [Ch.02 上下文经济学：精简 `CLAUDE.md` 与按需加载 `Skills` 体系](./claude/ch02_context_economics.md)
- [Ch.03 确定性防线：`Hooks` 生命周期门禁与实验性 Code Mode 批处理](./claude/ch03_hooks_code_mode.md)
- [Ch.04 从混沌脑暴到架构定稿：Claude Whiteboards 与结构化文档矩阵](./claude/ch04_whiteboards_docs.md)
- [Ch.05 终端直通画板：`/design`（Claude Design）交互原型与源码回流实战](./claude/ch05_design_canvas.md)
- [Ch.06 存量巨石系统逆向与微创技术债清理](./claude/ch06_legacy_governance.md)
- [Ch.07 多子代理分治（Subagents）与长时自主重构实战](./claude/ch07_subagents_refactoring.md)
- [Ch.08 最后一公里自动化：`/ship`、PR Steward 与团队治理防线](./claude/ch08_ship_pr_steward.md)
- [Ch.09 商业化实战：基于 Claude 打造高客单价企业级审计与情报 SaaS](./claude/ch09_enterprise_saas.md)
- [Ch.10 2026 前沿瞭望与产品冷思考：从 Claude Cowork 锐评到异步记忆演进](./claude/ch10_frontier_cowork_critique.md)
- [Ch.11 Claude API 开放平台实战 · 让模型读取本地测试结果](./claude/ch11_open_platform.md)

---

## 配套可运行工程与工具

- **[examples/claude-hooks-kit](./examples/claude-hooks-kit)**：包含可运行的 `PreToolUse` Bash 危险命令拦截器、敏感文件写保护与只读架构评审子代理配置。

---

## AI 编程实战蓝皮书系列

本仓库属于 **[AI 编程实战蓝皮书系列](https://book.pmer.cn/)**（总站源码仓：[aipmer/ai-coding-blue-books](https://github.com/aipmer/ai-coding-blue-books)），配套 [AI 协作规则生成器](https://book.pmer.cn/generator) 与 [工具对比总表](https://book.pmer.cn/compare)：

| 蓝皮书 | 在线阅读 | GitHub 仓库 | 核心聚焦 |
| :--- | :--- | :--- | :--- |
| Codex 蓝皮书 | [在线阅读](https://book.pmer.cn/codex/) | [aipmer/codex-blue-book](https://github.com/aipmer/codex-blue-book) | 深度推理、科研计算、后端与运维排错、0 到 1 工程交付 |
| **Claude 蓝皮书（本仓）** | [在线阅读](https://book.pmer.cn/claude/) | [aipmer/claude-blue-book](https://github.com/aipmer/claude-blue-book) | 需求沟通、方案规划、系统架构、高质量前端与大型代码库安全重构 |
| Gemini 蓝皮书 | [在线阅读](https://book.pmer.cn/gemini/) | [aipmer/gemini-blue-book](https://github.com/aipmer/gemini-blue-book) | 多模态视觉调试、方案双审、数据洞察与 Google 办公/云端算力 |
| Kimi 蓝皮书 | [在线阅读](https://book.pmer.cn/kimi/) | [aipmer/kimi-blue-book](https://github.com/aipmer/kimi-blue-book) | 百万字中文与专业文档深读、开源私有化部署、跨 IDE 与高并发协作 |

---

## English Version

# Claude Practical Blue Book: Programmable Primitives, Design Canvases & Legacy Refactoring

[Read Online (book.pmer.cn/en/claude/)](https://book.pmer.cn/en/claude/) | [Download English PDF](./claude_blue_book_en.pdf) | [Download Chinese PDF](./claude_blue_book_zh.pdf) | [Rules Generator](https://book.pmer.cn/en/generator)

> **Version v1.0.0 · Updated December 29, 2026**
> Focuses on requirements alignment, system architecture, high-craft frontend, long-horizon agent workflows, and safe legacy refactors with Claude 5.5, Hooks, Whiteboards, /design, and /ship.
>
> Independently authored by Hunk Wu ([pmer.cn](https://pmer.cn) / [@ai_pmer](https://x.com/ai_pmer)). Not affiliated with or endorsed by the model vendor.

## Chapters (English)

- [Ch.01 From Chat Coding to Programmable Engineering: Claude 5.5 & Core Primitives](./en/claude/ch01_programmable_platform.md)
- [Ch.02 Context Economics: Lean `CLAUDE.md` & On-Demand `Skills`](./en/claude/ch02_context_economics.md)
- [Ch.03 Deterministic Guardrails: `Hooks` & Experimental Code Mode](./en/claude/ch03_hooks_code_mode.md)
- [Ch.04 From Messy Brainstorms to Architecture: Claude Whiteboards & Workspaces](./en/claude/ch04_whiteboards_docs.md)
- [Ch.05 Terminal-to-Canvas: `/design` Prototypes & Direct Code Handoff](./en/claude/ch05_design_canvas.md)
- [Ch.06 Legacy Monolith Reverse Engineering & Minimally Invasive Debt Cleanup](./en/claude/ch06_legacy_governance.md)
- [Ch.07 Isolated Subagents & Long-Horizon Autonomous Refactoring](./en/claude/ch07_subagents_refactoring.md)
- [Ch.08 Closing the Last Mile: `/ship`, PR Steward & Team Governance](./en/claude/ch08_ship_pr_steward.md)
- [Ch.09 Commercial ToB SaaS: High-Margin Code Auditing & Document Intelligence](./en/claude/ch09_enterprise_saas.md)
- [Ch.10 2026 Frontier & Honest Critique: Claude Cowork, Computer Use & Async Memory](./en/claude/ch10_frontier_cowork_critique.md)
- [Ch.11 Claude API in practice · Let Claude query a local test result](./en/claude/ch11_open_platform.md)

## Companion Kits & Resources

- **[examples/claude-hooks-kit](./examples/claude-hooks-kit)**: Runnable `PreToolUse` Bash blocker, secret-file write guard, and read-only architecture reviewer subagent.

## AI Coding Blue Books Series

Part of the **[AI Coding Blue Books](https://book.pmer.cn/en/)** series (hub repo: [aipmer/ai-coding-blue-books](https://github.com/aipmer/ai-coding-blue-books)), with the interactive [Rules Generator](https://book.pmer.cn/en/generator) and [Tool Comparison](https://book.pmer.cn/en/compare):

| Blue Book | Online Reading | GitHub Repo | Core Focus |
| :--- | :--- | :--- | :--- |
| Codex Blue Book | [Read Online](https://book.pmer.cn/en/codex/) | [aipmer/codex-blue-book](https://github.com/aipmer/codex-blue-book) | Deep reasoning, research computing, backend/DevOps debugging, 0-to-1 delivery |
| **Claude Blue Book (this repo)** | [Read Online](https://book.pmer.cn/en/claude/) | [aipmer/claude-blue-book](https://github.com/aipmer/claude-blue-book) | Requirements alignment, architecture, high-craft frontend, Hooks & safe legacy refactors |
| Gemini Blue Book | [Read Online](https://book.pmer.cn/en/gemini/) | [aipmer/gemini-blue-book](https://github.com/aipmer/gemini-blue-book) | Multimodal UI debugging, dual-review planning, data insights, Workspace & Colab |
| Kimi Blue Book | [Read Online](https://book.pmer.cn/en/kimi/) | [aipmer/kimi-blue-book](https://github.com/aipmer/kimi-blue-book) | 1M-token document audits, open-weight self-hosting, ACP IDE workflows, Slides & 3D |

## Contributing & License

- Issues, errata, and topic requests are welcome in this repository's Issues tab.
- Full-site source and cross-book PRs live in [aipmer/ai-coding-blue-books](https://github.com/aipmer/ai-coding-blue-books) (see [CONTRIBUTING.md](./CONTRIBUTING.md)).
- Licensed under MIT & Apache-2.0. See [LICENSE](./LICENSE).
