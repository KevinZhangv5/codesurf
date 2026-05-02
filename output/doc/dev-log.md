# 本地开发记录

## 2026-05-02

### 环境搭建

```bash
git clone --depth 1 https://github.com/jasonkneen/codesurf.git
cd codesurf
npm install   # 约 23s，postinstall 自动 rebuild better-sqlite3 / node-pty
npm run build # 约 12s，构建 main + preload + renderer
```

### 打包问题及修复

**现象**：`npm run dist:mac` 报错：
```
EEXIST: file already exists, symlink '../examples/extensions/agent-kanban'
  -> '.../release/mac-arm64/CodeSurf.app/Contents/Resources/bundled-extensions/agent-kanban'
```

**原因**：`package.json` 的 `extraResources` 有两条冲突：
1. 第一条把 `examples/extensions/agent-kanban` 的真实文件拷贝到 `bundled-extensions/agent-kanban`
2. 第二条把整个 `bundled-extensions/` 拷贝时，遇到其中的 `agent-kanban` symlink，
   试图在已存在的目录上创建 symlink，EEXIST

**修复**：第二条加 filter 排除 `agent-kanban`：
```json
{ "from": "bundled-extensions", "to": "bundled-extensions",
  "filter": ["**/*", "!agent-kanban", "!agent-kanban/**"] }
```

打包产物：`release/CodeSurf-0.1.0-arm64.dmg`（约 212MB）

---

### 触控板画布平移 Bug 修复

**现象**：Mac 触控板两指滑动无法移动画布，只有 Cmd+滚轮缩放有效。

**定位**：`src/renderer/src/App.tsx` 约第 2482 行：
```typescript
const onWheel = (e: WheelEvent) => {
  if (!e.metaKey && !e.ctrlKey) return  // ← 两指滑动时直接 return
  ...
}
```
触控板两指滑动在 macOS 上产生的是普通 wheel 事件（无 metaKey），
被提前 return 掉，`deltaX/deltaY` 完全没有用于平移。

**修复**：
```typescript
const onWheel = (e: WheelEvent) => {
  e.preventDefault()
  if (e.metaKey || e.ctrlKey) {
    // 缩放逻辑不变
  } else {
    // 两指滑动 → 平移
    setViewport(v => ({ ...v, tx: v.tx - e.deltaX, ty: v.ty - e.deltaY }))
  }
}
```

**注意**：`e.preventDefault()` 必须提前调用（wheel listener 已是 `passive: false`），
否则浏览器会拦截默认滚动行为后仍不执行平移。

---

### 进程名说明

开发模式（`electron .`）进程名显示为 "Electron"，属于正常现象。
`productName: "CodeSurf"` 只在 `npm run dist:mac` 打包后生效。
