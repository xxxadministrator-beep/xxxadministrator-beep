### Hi, I'm Xu

**AI Agent & Systems Developer** — focused on **Agent Runtime**, **Prefix-Cache Context Engineering**, and **Sandboxed Execution**.

[![Internship](https://img.shields.io/badge/Status-Open_to_AI_Agent_%2F_LLM_App_Winter_Internship-1f6feb?style=flat-square)](mailto:xxxadministrator@gmail.com)
[![Email](https://img.shields.io/badge/Email-xxxadministrator%40gmail.com-24292f?style=flat-square)](mailto:xxxadministrator@gmail.com)

---

### Focus Areas

- **Agent Runtime Engineering** — Event-sourced execution loops, crash-resumable state, and deterministic record/replay testing (`$0` CI regression).
- **Cache-Aware Context Management** — Append-only context design, content-addressable (`SHA-256`) large-output spilling, and Longest-Common-Prefix (LCP) cache accounting across Anthropic & OpenAI-compatible APIs.
- **Controlled Multi-Agent & Local Safety** — Typed task contracts over isolated `git worktree`s, AST symbol-level conflict checks, and source-to-sink taint escalation without extra LLM guard latency.

---

### Featured Project

#### [minicode](https://github.com/xxxadministrator-beep/minicode) — Cache-Aware, Evidence-Gated AI Coding Agent Runtime
`Python 3.11+` · `asyncio` · `Pydantic v2` · `SQLite (WAL + FTS5)` · `Git Worktree` · `AST` · `MCP`

面向长程排错与多文件代码修改的本地 Coding Agent Runtime（六边形分层架构，53 个源码模块通过 `mypy --strict`）：

- **前缀缓存友好的上下文压缩**：大工具输出在入库前落盘至 `SHA-256` CAS 并按需 `read_blob` 回查，配合滞回水位分代归档避免原地改写击穿 KV Cache。在 DeepSeek `deepseek-chat` 实盘对照中，将服务端缓存命中率从朴素原地截断的 `42.3%` 提升至 **`86.2%`（0 次前缀失效）**，真实有效成本再降 **`57.3%`**（[实盘报告](https://github.com/xxxadministrator-beep/minicode/blob/main/evals/reports/LIVE_ABLATION_REPORT.md)）。
- **受控并行 Worktree 与 AST 冲突检测**：子任务通过强类型契约在独立 `git worktree` 中执行，由 Runtime 确定性跑通测试后回传有界结果信封（`<1600 chars`），合并前按 Python `ast` 区分同文件不同符号与同符号冲突。
- **可验证经验沉淀与确定性安全护栏**：仅从 `FAIL -> EDIT -> PASS` 恢复轨迹提取经验（`SQLite FTS5` 路由 + 文件指纹过期隔离）；基于 YAML 默认拒绝策略、引号感知链式 Shell 检查与会话污点追踪防御间接 Prompt 注入（[设计笔记与踩坑记录](https://github.com/xxxadministrator-beep/minicode/blob/main/docs/design-notes.md)）。

---

### Tech Stack

`Python` · `Asyncio` · `Pydantic` · `SQLite / FTS5` · `Git Internals` · `Prompt Caching` · `MCP / JSON-RPC` · `Pytest` · `GitHub Actions`

---

### Notes on How I Build

- **Measure real billing, not just raw token length** — cutting prompt length in-place often increases uncached prefill cost.
- **Put determinism at the boundary** — let LLMs propose edits, let runtimes enforce path jails, taint rules, and test exit codes.
- **Keep state local and inspectable** — SQLite WAL logs, JSONL traces, and replayable cassettes over opaque black-box pipelines.
