<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Xu · Drum Tower — AI Agent Runtimes, Multimodal Graph RAG &amp; Local-First Android" src="./assets/header-light.svg" width="100%" />
</picture>

<p align="left">
  <a href="mailto:xxxadministrator@gmail.com"><img src="https://img.shields.io/badge/Status-Open_to_AI_Agent_%2F_LLM_App_Winter_Internship-1f6feb?style=flat-square" alt="Status: Open to AI Agent / LLM App Winter Internship" /></a>
  <a href="mailto:xxxadministrator@gmail.com"><img src="https://img.shields.io/badge/Email-xxxadministrator%40gmail.com-24292f?style=flat-square" alt="Email: xxxadministrator@gmail.com" /></a>
</p>

偏系统工程取向的 AI 与 Android 开发者，专注构建边界清晰、状态可核查、本地优先（Local-First）的 **AI Agent Runtime**、**多模态知识库 RAG 系统** 与 **原生移动端工具**。

---

### 代表项目

| 项目 | 方向 | 核心结果 / 亮点 | 技术栈 |
| :--- | :--- | :--- | :--- |
| **[minicode](https://github.com/xxxadministrator-beep/minicode)** | AI Coding Agent Runtime | 前缀缓存友好压缩（DeepSeek 实盘 `n=1` 命中率 `42.3% → 86.2%`，有效成本较原地截断降 `57.3%`）、隔离 `git worktree` + AST 冲突检测、污点追踪护栏 | `Python` · `SQLite WAL/FTS5` · `MCP` |
| **[chronograph-rag](https://github.com/xxxadministrator-beep/chronograph-rag)** | 多模态双链与时序 RAG | 双向 `[[WikiLink]]` 1-Hop 图谱 + ONNX 精排 + 时序冲突消解（80 题 `Hit@1 98.53%`、`MRR@5 0.9926`），块级 SHA-256 增量同步耗时降 `99.9%` | `Python` · `BGE-M3` · `Qdrant` · `ONNX` |
| **[Auri（聆光）](https://github.com/xxxadministrator-beep/Auri)** | 通用 Android 蓝牙音频伴侣 | 五类设备 3D 立体展示、AGSL `RuntimeShader` 无边框光艺、后台直启全屏闹铃、全局 64 段 RBJ 调音与双层安全音量上限 | `Kotlin 2.2` · `Compose` · `AGSL` · `SQLite` |

---

#### 1. [minicode](https://github.com/xxxadministrator-beep/minicode) — 前缀缓存友好、证据门控的 AI Coding Agent Runtime
`Python 3.11+` · `Hexagonal Architecture (53 modules)` · `mypy --strict` · `GitHub Actions CI` · `MIT`

面向长程排错与多文件修改的本地 Coding Agent Runtime，围绕真实 API 计费、崩溃可恢复状态与确定性安全边界设计：

- **前缀缓存友好型上下文（`SHA-256` CAS + 分代只追加）**：大工具输出在入库前先落盘为 `SHA-256` 内容寻址对象，消息历史仅追加轻量句柄并按需 `read_blob` 回查，避免原地截断破坏 `Prefix Cache`（DeepSeek `deepseek-chat` 7 轮实盘对照 `n=1`：`0` 次 `prefix bust`，未命中 Token `13,595 → 2,408`，有效成本 `$0.008144 → $0.002148`）。
- **证据门控并行 `git worktree` 与 AST 冲突仲裁**：通过强类型 `TaskContract` 约束子任务写集租约（`writable_globs`）与确定性 `verification_cmd`，在独立 Worktree 执行并通过测试后回传有界结果信封（`<1600 chars`）；合并前用 Python `ast` 区分同文件不同符号与同符号冲突。
- **受控经验沉淀与确定性污点追踪（Taint Tracking）**：仅从 `FAIL → EDIT → PASS` 恢复轨迹提取经验，经 `SQLite FTS5` 路由并支持文件指纹漂移隔离；通过 YAML 默认拒绝策略、`PathJail`、引号感知 Shell 检查与会话级污点升级防御间接 Prompt 注入（离线 `9/9` 命中），零额外 LLM 风控延迟。
- **设计复盘**：真实踩坑（如 `deferred_tools` 放错位置导致误报前缀失效）、架构取舍与已知局限记录在 [`docs/design-notes.md`](https://github.com/xxxadministrator-beep/minicode/blob/main/docs/design-notes.md)。

#### 2. [chronograph-rag](https://github.com/xxxadministrator-beep/chronograph-rag) — 多模态双链与时序冲突感知的个人知识库 RAG
`Python` · `FastAPI` · `BGE-M3` · `RapidOCR` · `Qwen2.5-VL / Qwen3.8` · `Qdrant` · `ONNX Runtime`

面向个人第二大脑（双栏 PDF、Obsidian `[[WikiLink]]` 双链笔记、架构流程图与终端排障截图）的全链路多模态 RAG 系统：

- **成本感知三级多模态分流**：按尺寸/宽高比过滤装饰图（`0 Token`）→ 深色终端截图自动反色与 1.5× 放大后走本地 `RapidOCR` → 架构图与柱状图走 `Qwen2.5-VL-7B`，离线阶段结束后显式执行 `keep_alive=0` 释放显存。
- **经消融验证的双链图谱与精排链路**：基于 SQLite 构建双向 `[[WikiLink]]` 1-Hop 图谱，结合 `BGE-M3`（1024d）与 `Jieba BM25` 加权 RRF 粗排及 ONNX CUDA `BGE-Reranker` 精排。80 题全量消融（NVIDIA L4）中，单独开启 1-Hop 图谱不配精排时 `Hit@1` 反而由 `83.82%` 降至 `69.12%`（高入度枢纽笔记挤占 Top-1）；叠加 Cross-Encoder 精排、指数时间衰减冲突消解与 `CRAG` 拒答门控后达到 **`Hit@1 98.53%`**、**`MRR@5 0.9926`**、**新版优先率 `92.86%`**、**无答案拒答率 `100.0%`**。
- **双层 SHA-256 增量同步与反向索引 0 脏读**：通过 `file_hash + chunk_hash` 集合差集原地复用未修改块向量（全量冷构建 `219.3 s` → 单篇微调 `187.3 ms`，向量复用率 `66.7%`）；维护 `Doc_ID → Cache_Key` 反向索引，文档修改时级联清除关联 L1/L2 缓存（L1 `0.44 ms` / L2 `13.90 ms`，`pytest 3/3 passed`）。
- **评测口径说明**：检索消融为 80 题全量实测；L4 上 `Qwen3.8-27B 4-bit` 端到端生成与 RAGAS 裁判当前为 5 题分层 Smoke Test（`P50 6.94 s`、`P95 8.87 s`）。

#### 3. [Auri（聆光）](https://github.com/xxxadministrator-beep/Auri) — 通用 Android 蓝牙音频伴侣
`Kotlin 2.2` · `Jetpack Compose` · `AGSL RuntimeShader` · `Android 9–17` · `Android CI` · `MIT`

开源、无广告、无后台追踪、无麦克风录音权限的 Android 原生蓝牙耳机/音响伴侣（当前 `v2.2.4`，4 个 Release，63 个 Kotlin 源码文件，[Gitee 国内镜像](https://gitee.com/xxxadministrator/Auri)）：

- **多协议采集与五类设备 3D 展示**：自动识别 5 类音频设备（`TWS_CASE` / `OVER_EAR` / `EARBUDS` / `GENERIC` / `SPEAKER`）并提供 Blinn-Phong 3D 实时转台；五层免开软件唤醒（`CompanionDeviceService` + 静态广播 + 品牌自启动引导）与五重电量读取（BLE GATT `0x180F/0x2A19`、广播解析、HFP、Metadata、系统广播），坦诚标注硬件协议边界。
- **系统级音频 DSP 与护耳守护**：基于 `DynamicsProcessing` 实现全局 64 段 RBJ 参数均衡器（含前置衰减与 `-0.5 dB` 限幅）、6 频段 48 kHz 汉宁窗纯音测听、双层安全音量硬上限（120 ms / 400 ms 动态守护 + `-36 dB` 瞬时前置衰减）及单耳 165 Hz 声波清灰排水。
- **视觉工艺与本地化实用性**：AGSL `RuntimeShader` 无边框极光/星轨光艺（API 28–32 自动 Canvas 降级）；`AlarmManager.setAlarmClock → PendingIntent.getForegroundService` 后台直启全屏闹铃与系统日历双向同步；内置 WGS-84 → GCJ-02 / BD-09 坐标纠偏，一键唤起高德 / 百度 / 腾讯 / 花瓣地图（海外自动切换 OSM）。

---

### 工程原则

- **看真实成本与负向结果**：不只看 Prompt 总长度，也核对未命中 Prefill Token；保留消融中的负优化发现，如实标注 `n=1` 与 Smoke Test 样本量。
- **把确定性放在边界上**：让模型负责提案与语义理解，让 Runtime 负责 `PathJail`、污点规则、缓存失效、测试退出码与版本冲突门控。
- **本地优先且可观测**：SQLite WAL / FTS5 日志、可回放 Cassette、纯本机存储与清晰的隐私/硬件边界，拒绝不可审计的黑盒链路。

---

### 技术栈

- **AI 与后端**：`Python` · `Asyncio` · `Pydantic v2` · `FastAPI` · `BGE-M3 / Reranker` · `ONNX Runtime` · `Qdrant` · `RapidOCR` · `MCP / JSON-RPC`
- **移动端与图形**：`Kotlin` · `Jetpack Compose` · `Coroutines / StateFlow` · `AGSL RuntimeShader` · `Android Audio DSP / BLE`
- **系统与工程质量**：`SQLite (WAL / FTS5)` · `Git Worktree & Internals` · `Pytest` · `Ruff` · `mypy --strict` · `GitHub Actions`
