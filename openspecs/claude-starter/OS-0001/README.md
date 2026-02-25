---
id: OS-0001
title: Claude Starter（ai-claude-start）现状梳理与 GUI 化方案
progress: 0
---

# Claude Starter（ai-claude-start）现状梳理与 GUI 化方案

## 目的
- 说明 `ai-claude-start` 当前 CLI 的定位、能力边界与关键实现约束（安全存储、环境注入、可测试性）。
- 给出“改成界面形式（GUI/Web UI）”的可落地方案选型与最小闭环里程碑，便于后续按阶段实现。

## 结论 / 最短路径
- **推荐先做 Web UI（本机 127.0.0.1）**：新增 `claude-start ui`，启动本地服务并打开浏览器；复用现有 profile/credential/launch 逻辑，成本最低、跨平台最好、发布最轻。
- **桌面端作为第二阶段**：若需要“常驻/托盘/更强桌面集成”，再用 **Electron**（与现有 Node/TS 生态最贴合）或 **Tauri**（体积小但引入 Rust 工具链）封装同一套 core。
- **结构上先做一次轻量重构**：把“核心能力”抽成 `core` 模块（profile CRUD、token store、env sanitize + inject、doctor），CLI 与 UI 都只做薄封装。
- **安全红线**：UI 只监听 `127.0.0.1`，随机端口 + 一次性口令；token 永不写入前端可读持久化存储；对外输出/日志不得泄露 token。

<details>
<summary><strong>项目简介（当前 CLI 能力）</strong></summary>

- 项目：`ai-claude-start`（npm 全局/`npx` 可用），用于启动 Claude Code（Claude CLI）并注入不同供应商的 Anthropic-compatible 配置。
- 关键能力（来自当前 README 与代码目标）：
  - 多 Profile：支持多个 API 配置（Anthropic / Moonshot / BigModel / 自定义）。
  - 凭证安全存储：优先 `keytar`（系统级安全存储），不可用时回退到本地文件存储（需要明确风险提示）。
  - 环境净化：启动前清理已有 `ANTHROPIC_*` 环境变量，避免冲突；统一用 `ANTHROPIC_AUTH_TOKEN` 注入。
  - 可测试：支持 `--cmd` / `CLAUDE_CMD` 在无 Claude CLI 时做注入测试。
- 当前交互形态：
  - `setup / list / default / delete / doctor` 等子命令
  - 多 profile 时走交互式选择（Terminal）

</details>

<details>
<summary><strong>“界面形式”目标定义（我们到底要做什么 UI）</strong></summary>

- UI 的核心价值：
  - 用“表单 + 列表”的方式管理 profiles（增删改查、设置默认、查看凭证状态）。
  - 一键启动（选 profile → 传递 Claude 参数 → 启动 Claude CLI / 自定义 cmd）。
  - `doctor` 可视化：keytar 是否可用、Claude CLI 是否存在、当前注入会设置哪些变量等。
- 不做/延后（避免范围膨胀）：
  - 不在 UI 内实现聊天/IDE（仍由 Claude Code/Claude CLI 承担）。
  - 不做“云端账户系统”（一律本机离线管理）。
  - 不做“跨设备同步”（第二阶段再评估）。

</details>

<details>
<summary><strong>方案选型</strong></summary>

### 方案 A：Web UI（推荐 MVP）
- 形态：`claude-start ui` → 启动本地 HTTP 服务（仅 `127.0.0.1`）→ 自动打开浏览器。
- 技术建议：
  - 后端：Node/TypeScript（复用现有实现），提供本地 REST/JSON API。
  - 前端：轻量页面即可（可先用原生/简单框架，后续再升级 React/Vite）。
- 优点：
  - 跨平台、免打包、迭代快。
  - 更容易复用现有 node 运行时与 keytar 能力。
- 关键安全点：
  - 只监听 `127.0.0.1`；端口随机；首次打开页面需要一次性口令（CLI 控制台输出）。
  - token 只在提交时传给后端写入 keytar/文件；前端不落盘、不缓存到 LocalStorage。

### 方案 B：Electron 桌面端（第二阶段）
- 形态：独立 App（Windows/macOS/Linux），界面集成更强（托盘、开机启动、快捷启动等）。
- 优点：桌面体验更完整；可离线常驻。
- 代价：打包与签名、体积、原生依赖（keytar）适配成本更高。

### 方案 C：Tauri 桌面端（第二阶段备选）
- 优点：体积更小、安全模型更强。
- 代价：引入 Rust 工具链；对 Node 原生模块/系统 keychain 的集成需要额外评估。

</details>

<details>
<summary><strong>实施计划（按最小闭环推进）</strong></summary>

### M0：代码结构整理（为 CLI/UI 复用做准备）
- 抽取 core（不改行为）：
  - `core/profile`：读取/写入/校验 profile（name、baseUrl、model…）
  - `core/credential`：keytar + fallback file 的统一接口（并在 API 层保证不泄露 token）
  - `core/launch`：env sanitize + inject + spawn（含 `--cmd` / `CLAUDE_CMD`）
  - `core/doctor`：健康检查结果结构化输出

### M1：Web UI MVP（可用即可）
- 页面（最小集）：
  - Profiles 列表：显示 name/baseUrl/model/是否有 token/是否为 default
  - 新增/编辑 Profile：表单校验（必填项、URL 格式）
  - Token 设置：单独页/弹窗输入 token（只提交一次，不回显）
  - Doctor：以卡片/表格展示检查结果
  - Launch：选择 profile + 填 Claude 参数 → 启动
- 本地 API（最小集）：
  - `GET /api/profiles`
  - `POST /api/profiles`、`PUT /api/profiles/:name`、`DELETE /api/profiles/:name`
  - `POST /api/profiles/:name/token`
  - `POST /api/default`
  - `GET /api/doctor`
  - `POST /api/launch`

### M2：发布与回归
- `npm` 发布继续保持 CLI 入口不变；`ui` 作为新增子命令/入口。
- 增加回归用例：确保 CLI 行为不变；UI 的 API 覆盖核心路径（含错误分支）。

</details>

<details>
<summary><strong>风险与门禁</strong></summary>

- 安全：
  - token 在任何日志/错误中必须脱敏（例如只显示前 4/后 4）。
  - fallback 文件存储需要在 UI/CLI 中明确告知风险与存放路径。
- 兼容性：
  - keytar 在不同 OS/CI 环境可能不可用：`doctor` 必须可解释，并提供替代路径。
- 门禁（每次发布前自检）：
  - 新增 UI 不得破坏 `setup/list/default/delete/doctor` 现有行为。
  - 关键路径（profile CRUD、token store、launch、doctor）都有自动化测试覆盖。

</details>

<details>
<summary><strong>附录：发布与门禁信息</strong></summary>

- 最后更新时间：2026-02-25 13:16:38 +08:00
- 发布电脑：P00949B；文档目录（绝对路径）：D:\\ai-github\\ai-claude-start\\openspecs\\claude-starter\\OS-0001\\

</details>
