# Claude Code

Claude Code 是 Anthropic 官方推出的 Claude 命令行工具。它通过自然语言对话提供交互式编程助手能力，帮助完成各类软件工程任务。

## 概览

Claude Code 是一个基于终端的应用，使用 React 和 Ink 构建，提供丰富的交互式体验，可用于：
- 代码分析与导航
- 文件操作与编辑
- Shell 命令执行
- 任务管理与跟踪
- Git 操作
- 以及更多功能

## 架构

### 技术栈
- **运行时**：Bun
- **UI 框架**：React + Ink（用于终端 UI）
- **语言**：TypeScript
- **状态管理**：基于 React hooks 的自定义状态管理

### 关键组件

#### 核心系统
- **Commands**（`src/commands/`）：CLI 命令实现，包括 Git 操作、文件管理与配置
- **Tools**（`src/tools/`）：用于各类操作的 Agent 工具（Bash、File、Grep 等）
- **Components**（`src/components/`）：终端 UI 的 React 组件
- **Services**（`src/services/`）：用于 API 调用、分析与集成的后端服务

#### 入口点
- **CLI Entry**（`src/entrypoints/cli.tsx`）：主 CLI 入口
- **Init**（`src/entrypoints/init.ts`）：初始化逻辑
- **Main**（`src/main.tsx`）：核心应用编排

#### 专项能力
- **Skills**（`src/skills/`）：可扩展技能系统，用于自定义能力
- **MCP**（`src/services/mcp/`）：Model Context Protocol 集成
- **Vim**（`src/vim/`）：Vim 键位支持
- **Ink**（`src/ink/`）：自定义终端渲染引擎

## 功能特性

### 交互式辅助
- 自然语言代码查询
- 上下文感知建议
- 多步骤任务执行
- 基于 Agent 的自动化

### 文件操作
- 带安全检查的文件读/写/编辑
- 基于模式的文件搜索（Glob）
- 内容搜索（Grep）
- 语法感知编辑

### 开发工具
- 带权限控制的 Bash 命令执行
- Git 集成（status、diff、commit、push）
- 用于代码智能的 LSP 支持
- Notebook 编辑（`.ipynb` 文件）

### 项目管理
- 任务创建与跟踪
- 面向复杂实现的 Plan 模式
- 支持隔离环境的 Worktree
- 会话历史与恢复

### 安全与控制
- 基于权限的工具执行
- Bash 命令沙箱模式
- 可配置的安全规则
- 对破坏性操作进行用户确认

## 安装

```bash
# 克隆仓库
git clone https://github.com/aaron-cwt/claude-code-learn.git

# 进入项目目录
cd claude-code-learn

# 安装依赖（需要 Bun）
bun install
```

## 使用

```bash
# 启动 Claude Code
bun run start

# 或直接使用 CLI
bun run cli
```

## 开发

```bash
# 以开发模式运行
bun run dev

# 构建项目
bun run build

# 运行测试
bun test

# 类型检查
bun run typecheck

# 代码检查
bun run lint
```

## 项目结构

```
├── src/
│   ├── assistant/       # Assistant 模式功能
│   ├── bootstrap/       # 应用启动引导
│   ├── bridge/          # 桥接通信
│   ├── buddy/           # Buddy 系统
│   ├── cli/             # CLI 工具函数
│   ├── commands/        # 命令实现
│   ├── components/      # React 组件
│   ├── constants/       # 常量
│   ├── context/         # 上下文管理
│   ├── coordinator/     # Coordinator 模式
│   ├── entrypoints/     # 应用入口点
│   ├── history.ts       # 历史记录管理
│   ├── hooks/           # React hooks
│   ├── ink/             # 终端渲染
│   ├── interactiveHelpers.tsx
│   ├── keybindings/     # 键位定义
│   ├── main.tsx         # 主编排逻辑
│   ├── memdir/          # 内存目录
│   ├── migrations/      # 数据迁移
│   ├── plugins/         # 插件系统
│   ├── query.ts         # 查询处理
│   ├── QueryEngine.ts   # 查询引擎
│   ├── remote/          # 远程功能
│   ├── replLauncher.tsx # REPL 启动器
│   ├── schemas/         # 数据结构定义
│   ├── screens/         # 界面定义
│   ├── server/          # 服务端功能
│   ├── services/        # 后端服务
│   ├── setup.ts         # 初始化逻辑
│   ├── skills/          # 技能系统
│   ├── state/           # 状态管理
│   ├── tasks/           # 任务系统
│   ├── tools/           # 工具实现
│   ├── types/           # TypeScript 类型
│   ├── utils/           # 工具函数
│   ├── vim/             # Vim 键位
│   └── voice/           # 语音功能
├── package.json
├── tsconfig.json
└── README.md
```

## 关键技术与依赖

- **Bun**：快速的 JavaScript 运行时与打包工具
- **React**：UI 框架
- **Ink**：用于构建交互式命令行应用的 React 库
- **Commander.js**：CLI 框架
- **Chalk**：终端样式库
- **Zod**：Schema 校验库
- **TypeScript**：类型安全的 JavaScript

## 许可协议

本仓库用于个人学习与研究。
本项目包含基于原项目（Claude Code）结构/思路的学习性内容。
原项目及其相关内容版权归 [Anthropic](https://www.anthropic.com/) 所有，原始权利声明与许可条款优先适用。
除非获得原权利人明确授权，本仓库内容不得用于商业用途或二次分发。
