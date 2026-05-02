# CodeSurf 项目概览

## 是什么

CodeSurf 是一个基于 Electron 的桌面应用，定位为「AI Agent 的无限画布工作台」。
用户可以在一张 2D 无限画布上摆放各种 block（终端、Chat、代码编辑器、浏览器、笔记、看板），
也支持传统的标签页/布局视图。

## 技术栈

| 层 | 技术 |
|----|------|
| 桌面框架 | Electron 40.x |
| 构建工具 | electron-vite + Vite 7 |
| 前端 | React 19 + TypeScript |
| 样式 | Tailwind CSS 4 |
| 终端 | xterm / @xterm + node-pty |
| 编辑器 | Monaco Editor |
| 数据库 | better-sqlite3（本地 SQLite） |
| AI SDK | @anthropic-ai/claude-agent-sdk |
| 包管理 | npm（postinstall 自动 rebuild 原生模块） |

## 目录结构

```
src/
  main/       Electron 主进程（IPC、DB、MCP server、扩展加载）
  preload/    预加载桥接脚本
  renderer/   React 渲染进程（画布、block 组件、UI）
  shared/     主进程与渲染进程共用类型
resources/    图标等构建资源
packages/     子包（context-relay 等）
bundled-extensions/  内置扩展（agent-kanban 等）
examples/     扩展示例
bin/          CLI 入口（codesurf / codesurfd）
scripts/      构建辅助脚本
output/       本地产出（文档、日志等，不提交构建产物）
```

## 数据存储

- 应用数据：`~/.codesurf/db/codesurf.db`（SQLite，schema 版本化迁移）
- 工作区文件：`~/codesurf/workspaces/`
- Electron userData：`~/Library/Application Support/CodeSurf`

## 核心架构要点

### 画布（Infinite Canvas）
- 入口：`src/renderer/src/App.tsx`（单文件，约 2500 行）
- 状态：`viewport = { tx, ty, zoom }`，用 `useState` 管理
- 变换通过 CSS `transform: translate + scale` 应用到画布 DOM
- 拖拽平移：mousedown 检测 `isPan`（中键 / Cmd+左键 / Space+左键）
- 惯性：mouseup 时用 `requestAnimationFrame` + 摩擦系数 0.92 模拟
- 缩放：wheel + metaKey/ctrlKey，范围 [0.25, 2.0]

### 扩展系统
- 扩展放在 `bundled-extensions/` 或用户目录
- 主进程扫描并加载，通过 IPC 与渲染进程通信
- 内置 Agent Kanban 扩展，含 MCP server（端口动态分配）

### MCP 集成
- 主进程启动本地 MCP server，渲染进程可调用 AI 工具
- `.mcp.json` 配置 MCP 端点

## 打包

```bash
# macOS DMG（arm64）
npm run dist:mac

# 输出位置
release/mac-arm64/CodeSurf.app
release/CodeSurf-0.1.0-arm64.dmg
```

注意：`dist:mac` 会触发 before-build 脚本重新 rebuild 原生模块。

## 开发模式运行

```bash
npm install          # 安装依赖并 rebuild 原生模块
npm run dev          # 开发模式（HMR）
# 或者：
./node_modules/.bin/electron .   # 直接跑已构建产物
```
