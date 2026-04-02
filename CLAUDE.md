# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在处理此代码仓库中的代码时提供指导。

## 项目概述

这是 Anthropic 官方 Claude Code CLI 工具的**逆向工程/反编译**版本。目标是恢复核心功能，同时精简次要能力。许多模块是存根或通过功能标志关闭的。代码库约有 1341 个 tsc 错误来自反编译（大部分是 `unknown`/`never`/`{}` 类型）——这些**不会**阻止 Bun 运行时执行。

## 命令

```bash
# 安装依赖
bun install

# 开发模式（通过 Bun 直接执行）
bun run dev
# 等同于：bun run src/entrypoints/cli.tsx

# 管道模式
echo "say hello" | bun run src/entrypoints/cli.tsx -p

# 构建（输出 dist/cli.js，约 25MB）
bun run build
```

未配置测试运行器。未配置 linter。

## 架构

### 运行时与构建

- **运行时**：Bun（不是 Node.js）。所有导入、构建和执行都使用 Bun API。
- **构建**：`bun build src/entrypoints/cli.tsx --outdir dist --target bun` —— 单文件打包。
- **模块系统**：ESM（`"type": "module"`），带 `react-jsx` 转换的 TSX。
- **Monorepo**：Bun workspaces —— 内部包位于 `packages/`，通过 `workspace:*` 解析。

### 入口与引导

1. **`src/entrypoints/cli.tsx`** —— 真正的入口点。在顶部注入运行时 polyfill：
   - `feature()` 始终返回 `false`（所有功能标志被禁用，跳过未实现的分支）。
   - `globalThis.MACRO` —— 模拟构建时宏注入（VERSION、BUILD_TIME 等）。
   - `BUILD_TARGET`、`BUILD_ENV`、`INTERFACE_TYPE` 全局变量。
2. **`src/main.tsx`** —— Commander.js CLI 定义。解析参数，初始化服务（认证、分析、策略），然后启动 REPL 或在管道模式运行。
3. **`src/entrypoints/init.ts`** —— 一次性初始化（遥测、配置、信任对话框）。

### 核心循环

- **`src/query.ts`** —— 主 API 查询函数。向 Claude API 发送消息，处理流式响应，处理工具调用，并管理对话轮次循环。
- **`src/QueryEngine.ts`** —— 包装 `query()` 的高级编排器。管理对话状态、压缩、文件历史快照、归因和轮次级记账。由 REPL 屏幕使用。
- **`src/screens/REPL.tsx`** —— 交互式 REPL 屏幕（React/Ink 组件）。处理用户输入、消息显示、工具权限提示和键盘快捷键。

### API 层

- **`src/services/api/claude.ts`** —— 核心 API 客户端。构建请求参数（系统提示、消息、工具、beta），调用 Anthropic SDK 流式端点，并处理 `BetaRawMessageStreamEvent` 事件。
- 支持多个提供商：Anthropic 直连、AWS Bedrock、Google Vertex、Azure。
- 提供商选择在 `src/utils/model/providers.ts`。

### 工具系统

- **`src/Tool.ts`** —— 工具接口定义（`Tool` 类型）和工具函数（`findToolByName`、`toolMatchesName`）。
- **`src/tools.ts`** —— 工具注册表。组装工具列表；某些工具通过 `feature()` 标志或 `process.env.USER_TYPE` 条件加载。
- **`src/tools/<ToolName>/`** —— 每个工具在自己的目录中（例如 `BashTool`、`FileEditTool`、`GrepTool`、`AgentTool`）。
- 工具定义：`name`、`description`、`inputSchema`（JSON Schema）、`call()`（执行），以及可选的用于渲染结果的 React 组件。

### UI 层（Ink）

- **`src/ink.ts`** —— 带 ThemeProvider 注入的 Ink 渲染包装器。
- **`src/ink/``** —— 自定义 Ink 框架（分叉/内部）：自定义 reconciler、钩子（`useInput`、`useTerminalSize`、`useSearchHighlight`）、虚拟列表渲染。
- **`src/components/`** —— 通过 Ink 在终端渲染的 React 组件。关键组件：
  - `App.tsx` —— 根提供者（AppState、Stats、FpsMetrics）。
  - `Messages.tsx` / `MessageRow.tsx` —— 对话消息渲染。
  - `PromptInput/` —— 用户输入处理。
  - `permissions/` —— 工具权限审批 UI。
- 组件使用 React Compiler 运行时（`react/compiler-runtime`）—— 反编译输出中有贯穿各处的 `_c()` 记忆化调用。

### 状态管理

- **`src/state/AppState.tsx`** —— 中心应用状态类型和上下文提供者。包含消息、工具、权限、MCP 连接等。
- **`src/state/store.ts`** —— AppState 的 Zustand 风格存储。
- **`src/bootstrap/state.ts`** —— 模块级单例，用于会话级状态（会话 ID、CWD、项目根目录、令牌计数）。

### 上下文与系统提示

- **`src/context.ts`** —— 为 API 调用构建系统/用户上下文（git 状态、日期、CLAUDE.md 内容、记忆文件）。
- **`src/utils/claudemd.ts`** —— 从项目层级发现和加载 CLAUDE.md 文件。

### 功能标志系统

所有 `feature('FLAG_NAME')` 调用来自 `bun:bundle`（构建时 API）。在此反编译版本中，`feature()` 在 `cli.tsx` 中被 polyfill 为始终返回 `false`。这意味着所有 Anthropic 内部功能（COORDINATOR_MODE、KAIROS、PROACTIVE 等）都被禁用。

### 存根/删除的模块

| 模块 | 状态 |
|------|------|
| Computer Use（`@ant/*`） | `packages/@ant/` 中的存根包 |
| `*-napi` 包（audio、image、url、modifiers） | `packages/` 中的存根（除了 `color-diff-napi` 是完全实现的） |
| Analytics / GrowthBook / Sentry | 空实现 |
| Magic Docs / Voice Mode / LSP Server | 已移除 |
| Plugins / Marketplace | 已移除 |
| MCP OAuth | 简化版 |

### 关键类型文件

- **`src/types/global.d.ts`** —— 声明 `MACRO`、`BUILD_TARGET`、`BUILD_ENV` 和内部 Anthropic 专用标识符。
- **`src/types/internal-modules.d.ts`** —— `bun:bundle`、`bun:ffi`、`@anthropic-ai/mcpb` 的类型声明。
- **`src/types/message.ts`** —— 消息类型层次结构（UserMessage、AssistantMessage、SystemMessage 等）。
- **`src/types/permissions.ts`** —— 权限模式和结果类型。

## 使用此代码库

- **不要尝试修复所有 tsc 错误** —— 它们来自反编译，不影响运行时。
- **`feature()` 始终为 `false`** —— 功能标志背后的任何代码在此版本中都是死代码。
- **React Compiler 输出** —— 组件有反编译的记忆化样板代码（`const $ = _c(N)`）。这是正常的。
- **`bun:bundle` 导入** —— 在 `src/main.tsx` 等文件中，`import { feature } from 'bun:bundle'` 在构建时工作。在开发时，`cli.tsx` 中的 polyfill 提供它。
- **`src/` 路径别名** —— tsconfig 将 `src/*` 映射到 `./src/*`。像 `import { ... } from 'src/utils/...'` 这样的导入是有效的。
