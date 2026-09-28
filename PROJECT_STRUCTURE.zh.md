# DeepSeek Harness 项目结构说明

DeepSeek Harness 是一个基于 Cordis 插件体系的 AI Agent 运行时（harness）：核心是一个"代理循环"（agent loop），把 LLM、工具执行、会话持久化、GUI 客户端等全部以插件形式组装起来。几乎所有功能都拆成了 `packages/` 下的独立小包。

## 顶层目录

| 目录 | 作用 |
| --- | --- |
| `packages/` | 项目的主体，60+ 个 `@deepseek-ai/dsh-*` 插件包，每个包一个功能（见下文分组详解） |
| `apps/` | 可运行的应用程序 |
| `vendor/` | 第三方依赖 Cordis 框架的"锁定源码副本"（vendored），便于统一修改和审计 |
| `native/` | Node 原生插件（node-addon）的 C++/构建源码，用于需要原生性能的部分 |
| `python/` | Python 版 SDK / 运行时，让 Python 侧也能驱动/对接 harness |
| `docs/` | 架构文档、开发指南、术语表、变更决策记录（cookbook）等 |
| `website/` | 用 VitePress 构建生成的文档网站 |
| `scripts/` | 各类工程门禁脚本：类型检查、文档同步、覆盖率、克隆检测、配置校验等 |
| `benchmarks/` | 性能基准测试与性能回归门禁 |
| `snapshots/` | 录制好的会话快照，用于"无 API Key 回放测试"（确定性回归验证） |
| `patches/` | pnpm patch 补丁，用于给第三方 npm 依赖打本地补丁 |
| `.agents/` | 给 AI 编码代理用的技能（skills）与历史决策笔记（notes） |
| `.github/` | GitHub CI 工作流、模板等 |
| `.claude/` | Claude Code 的本仓库配置 |

## `apps/` — 应用层

| 目录 | 作用 |
| --- | --- |
| `apps/cli/` | `dsh` 命令行入口，从源码直接启动任务（headless 模式） |
| `apps/web/` | Web 版界面（浏览器中运行的 GUI） |
| `apps/desktop/` | 桌面版（Electron 类）应用 |
| `apps/desktop-host/` | 桌面应用的宿主进程/承载层 |

## `packages/` — 插件包（按功能分组）

### 核心与模型

| 包 | 作用 |
| --- | --- |
| `core` | 核心：agent loop、会话 API、工具注册、模型请求的基础抽象（最核心的包） |
| `llm` | 各家模型提供商（provider）的接入实现 |
| `typert` | 类型图谱（type graph），处理模型输入输出的类型化描述 |
| `compaction` | 上下文压缩：会话太长时自动摘要压缩，节省 token |
| `context` | 请求上下文管理（每次模型请求的上下文组织） |
| `preset` | agent 组合预设：把一组插件/配置组合成一个"agent 人设" |

### 会话与数据

| 包 | 作用 |
| --- | --- |
| `session` | 持久化会话：会话日志落盘、格式版本管理（SQLite 等） |
| `session-query` | 会话的浏览、搜索、导出 |
| `attachment` | 二进制附件（图片、文件）的存储管理 |
| `spill` | 输出溢出：过长的工具输出转存到文件，避免撑爆上下文 |
| `storage` | 非会话类的通用存储 |
| `workspace` | 工作区实体（工作区/项目级别的管理） |
| `feedback` | 人类反馈记录 |
| `identity` | 匿名身份标识 |
| `settings` | 用户设置 |
| `credentials` | 凭据与授权管理 |
| `telemetry` | 遥测（内含 `otel` OpenTelemetry 实现） |

### 工具执行（agent 能用的"手和脚"）

| 包 | 作用 |
| --- | --- |
| `shell` | 命令行执行工具（agent 跑 shell 命令的入口） |
| `subprocess` | 子进程管理（fork/管理 agent 起的子进程） |
| `terminal` | 持久终端（保持会话状态的终端） |
| `ssh` | SSH 远程执行 |
| `sandbox` | 进程沙箱/进程隔离（限制命令的权限） |
| `fs` | 文件系统访问（读/写/搜索文件的工具） |
| `web` | 网络工具（网页搜索、网页抓取） |
| `lsp` | 语言服务器（LSP）集成，提供代码诊断等 |
| `mcp` | 接入外部 MCP 工具 |
| `computer-use` | 电脑操作（鼠标键盘、截屏等，类 Claude computer use） |
| `browser-use` | 浏览器自动化操作 |
| `document` | 文档处理（内含 `office-to-pdf` 等） |
| `skill` | 技能（skill）加载机制，类似 Claude Code 的 skills |
| `todo` | todo_list 工具（agent 写任务清单） |
| `plan` | 规划工具（agent 记录计划） |
| `goal` | 会话目标管理 |
| `deliverables` | 回合交付物（turn deliverables）：agent 一轮输出的正式成果 |

### Agent 编排与扩展

| 包 | 作用 |
| --- | --- |
| `subagent` | 子代理：把任务委派给独立的子 agent |
| `jobs` | 后台任务 |
| `workflow` | 工作流执行 |
| `schedule` | 定时/延时后续任务 |
| `bundle` | profile 打包（一组配置打成 bundle） |
| `guard` | 循环/工具防护（防止死循环、危险调用） |
| `extensions` | 运行时自我扩展（agent 可以给自己装插件） |
| `hooks` | Claude Code / Codex 风格的 hooks 桥接 |
| `interaction` | 人在回路交互（agent 向用户提问、等待确认） |
| `acp` | 自动化专用的 ACP 协议 |
| `webhook` | Webhook 入站（外部事件触发 agent） |
| `ptc-runtime` | PTC（程序式工具调用）执行运行时 |

### 宿主与界面

| 包 | 作用 |
| --- | --- |
| `host` | GUI 宿主：把各插件聚合成一个可被 GUI 驱动的进程 |
| `client` | GUI 客户端的业务逻辑包（配合 `apps/web` / `apps/desktop`） |
| `sdk` | JSON-RPC SDK：外部程序通过它和 harness 通信 |
| `api` | 远程 BFF（Backend-for-Frontend）HTTP 服务 |
| `boot` | 应用启动引导（装配插件、加载 cordis.yml 配置） |

### 基础设施

| 包 | 作用 |
| --- | --- |
| `util` | 零依赖工具函数库 |
| `test-support` | 测试基础设施（fixture、mock 等） |
| `runtime-diagnostics` | 运行时不变量断言（自检） |
| `experimental` | 实验性原型包（API 不稳定） |

## 其他重要文件

- `AGENTS.md` — 根目录的仓库规则总纲（给人类和 AI 代理都看），必读。
- `cordis.yml` / 各处配置 — 插件装配清单，定义启动哪些插件及参数。
- `pnpm-workspace.yaml` — pnpm monorepo 工作区声明。
- `Makefile` — `make web|desktop|build` 等快捷命令。
- `SAFETY.md`、`BRAND_GUIDELINES.md`、`CONTRIBUTING.md` — 安全说明、品牌规范、贡献指南。

## 一次任务大致的流转

`apps/cli`（或 Web/桌面）→ `boot` 启动并装配插件 → `core` 的 agent loop 开始 → `llm` 调模型 → 模型要求调用工具 → `shell`/`fs`/`web` 等工具包执行 → 结果经 `compaction`/`spill` 控制体积 → 每一步事件写入 `session` 持久化 → GUI 客户端通过 `sdk`/`api` 实时展示。
