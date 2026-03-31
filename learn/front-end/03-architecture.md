# 🏛️ 第三章：架构设计（Architecture）

> 本章深入理解 Storybook 的整体架构、核心模块划分、Manager/Preview 分离模型、通信机制和构建流程。

---

## 3.1 整体架构概览

Storybook 的架构可以理解为一个 **三层模型**：

```mermaid
graph TB
    subgraph "用户层"
        U1[.storybook/main.ts<br/>主配置]
        U2[.storybook/preview.ts<br/>预览配置]
        U3["*.stories.tsx<br/>Story 文件"]
    end
    
    subgraph "核心层（Core）"
        direction TB
        CS[Core Server<br/>开发服务器 & 静态构建]
        BM[Builder Manager<br/>构建管理界面]
        BP[Builder<br/>Vite / Webpack]
    end
    
    subgraph "运行时层"
        direction LR
        MG[Manager<br/>管理界面<br/>React SPA]
        PV[Preview<br/>组件渲染<br/>iframe]
        CH[Channel<br/>双向通信]
        MG <-->|事件| CH
        CH <-->|事件| PV
    end
    
    U1 --> CS
    U2 --> PV
    U3 --> BP
    CS --> BM
    CS --> BP
    BM --> MG
    BP --> PV
```

### 关键设计决策

| 决策 | 原因 |
|------|------|
| Manager 和 Preview 分离 | 组件渲染环境完全隔离，避免 Storybook UI 的样式/脚本污染用户组件 |
| iframe 渲染 Preview | 提供真正的隔离环境，模拟真实浏览器渲染 |
| Channel 通信 | 跨 iframe 通信的标准解决方案，支持 PostMessage 和 WebSocket |
| 插件化架构 | 通过 Addons 扩展功能，保持核心精简 |

---

## 3.2 Monorepo 结构

Storybook 是一个大型 monorepo，包含约 40+ 个包：

```mermaid
graph TD
    subgraph "核心包（Core）"
        CORE["storybook<br/>（code/core）"]
    end
    
    subgraph "渲染器（Renderers）"
        R1[react]
        R2[vue3]
        R3[svelte]
        R4[angular]
        R5[web-components]
        R6[html]
        R7[preact]
    end
    
    subgraph "构建器（Builders）"
        B1[builder-vite]
        B2[builder-webpack5]
    end
    
    subgraph "框架集成（Frameworks）"
        F1[react-vite]
        F2[react-webpack5]
        F3[vue3-vite]
        F4[nextjs]
        F5[sveltekit]
        F6[angular]
        F7[...]
    end
    
    subgraph "插件（Addons）"
        A1[addon-docs]
        A2[addon-a11y]
        A3[addon-themes]
        A4[addon-vitest]
        A5[addon-links]
    end
    
    F1 --> R1
    F1 --> B1
    F2 --> R1
    F2 --> B2
    F3 --> R2
    F3 --> B1
    
    R1 & R2 & R3 --> CORE
    B1 & B2 --> CORE
    A1 & A2 & A3 --> CORE
```

### 三层抽象

| 层级 | 角色 | 示例 |
|------|------|------|
| **Renderer**（渲染器） | 将 UI 框架挂载到 DOM | `@storybook/react` |
| **Builder**（构建器） | 打包和服务 Storybook | `@storybook/builder-vite` |
| **Framework**（框架集成） | 渲染器 + 构建器 + 框架配置 | `@storybook/react-vite` |

#### 为什么这样分层？

> 🧱 想象你在建一个展厅。**渲染器**是展品的展示方式（怎么摆放），**构建器**是展厅的基础设施（供电、空调），**框架集成**是一个完整的"交钥匙方案"（把展示方式和基础设施打包，还附带装修风格）。

这种分层让 Storybook 可以通过组合不同的渲染器和构建器来支持 14+ 种框架组合，而不需要为每种组合编写独立的实现。

---

## 3.3 Manager 与 Preview

### Manager（管理界面）

Manager 是 Storybook 的外部 UI，是一个独立的 React 单页应用：

```mermaid
graph TD
    subgraph "Manager UI"
        ROOT[Root] --> HP[HelmetProvider]
        HP --> LP[LocationProvider]
        LP --> MAIN[Main]
        MAIN --> MP[ManagerProvider]
        MP --> TP[ThemeProvider]
        TP --> LAY[LayoutProvider]
        LAY --> APP[App]
        
        APP --> SIDEBAR[侧边栏<br/>Story 列表]
        APP --> TOOLBAR[工具栏<br/>Globals 控制]
        APP --> PANEL[面板区<br/>Controls / Actions / Docs]
        APP --> PREVIEW_FRAME[Preview iframe]
    end
```

**职责**：
- 展示 Story 列表（侧边栏导航）
- 提供 Addon 面板（Controls、Actions、Docs 等）
- 管理全局状态（Globals、选中的 Story）
- 托管 Preview iframe

### Preview（预览渲染）

Preview 运行在一个 `<iframe>` 中，负责实际渲染用户组件：

```mermaid
graph TD
    subgraph "Preview iframe"
        PR[Preview Runtime] --> PWS[PreviewWithSelection]
        PWS --> PW[PreviewWeb]
        PW --> SS[StoryStore]
        SS --> AS[ArgsStore]
        SS --> GS[GlobalsStore]
        SS --> SIS[StoryIndexStore]
        
        PW --> WV[WebView]
        WV --> CANVAS[Canvas<br/>组件渲染区]
    end
```

**职责**：
- 加载和缓存 Story 模块
- 管理 Args 和 Globals 状态
- 执行 Loaders 和 Decorators
- 渲染组件到 Canvas
- 执行 Play Functions

### 为什么分离？

| 优点 | 说明 |
|------|------|
| 样式隔离 | Storybook UI 的样式不会影响用户组件 |
| 脚本隔离 | 避免全局变量冲突 |
| 安全性 | iframe 提供沙箱环境 |
| 灵活性 | Preview 可以使用不同的构建工具和框架 |

---

## 3.4 Channel 通信机制

Manager 和 Preview 之间通过 **Channel** 进行双向通信。

### 通信架构

```mermaid
sequenceDiagram
    participant M as Manager
    participant C as Channel
    participant P as Preview
    
    Note over C: PostMessage Transport<br/>+ WebSocket Transport (dev)
    
    M->>C: emit('SET_CURRENT_STORY', { id })
    C->>P: 转发事件
    P->>P: 加载并渲染 Story
    P->>C: emit('STORY_RENDERED', { id })
    C->>M: 转发事件
    M->>M: 更新 UI 状态
    
    Note over M,P: Args 更新流程
    M->>C: emit('UPDATE_STORY_ARGS', { args })
    C->>P: 转发事件
    P->>P: 更新 Args 并重渲染
    P->>C: emit('STORY_ARGS_UPDATED', { args })
    C->>M: 转发事件
    M->>M: 更新 Controls 面板
```

### 两种传输层

**PostMessage Transport**（默认）：
- 用于同源 iframe 通信
- 通过 `window.postMessage()` API
- 使用 `telejson` 序列化（支持 RegExp、Date、Error 等复杂类型）
- 有事件缓冲机制（在连接建立前缓存事件）

**WebSocket Transport**（开发模式）：
- 用于跨域或开发模式
- 支持心跳机制（15 秒间隔 + 5 秒延迟容忍）
- 自动重连

### 核心事件列表

| 类别 | 事件 | 方向 | 说明 |
|------|------|------|------|
| Story 选择 | `SET_CURRENT_STORY` | M→P | 选中某个 Story |
| | `CURRENT_STORY_WAS_SET` | P→M | 确认 Story 已选中 |
| Story 渲染 | `STORY_RENDERED` | P→M | Story 渲染完成 |
| | `STORY_ERRORED` | P→M | Story 渲染出错 |
| Args 管理 | `UPDATE_STORY_ARGS` | M→P | 更新 Args |
| | `STORY_ARGS_UPDATED` | P→M | Args 已更新 |
| | `RESET_STORY_ARGS` | M→P | 重置 Args |
| Globals | `UPDATE_GLOBALS` | 双向 | 更新全局变量 |
| | `GLOBALS_UPDATED` | 双向 | 全局变量已更新 |
| 索引 | `STORY_INDEX_INVALIDATED` | Server→M | Story 索引需刷新 |
| 控制 | `FORCE_RE_RENDER` | M→P | 强制重渲染 |
| | `FORCE_REMOUNT` | M→P | 强制重新挂载 |

---

## 3.5 Story 处理流水线

一个 Story 从文件到渲染，经过以下流水线：

```mermaid
graph TD
    A["*.stories.tsx<br/>Story 文件"] -->|AST 索引| B[StoryIndexGenerator<br/>生成索引]
    B -->|Story ID 列表| C[Manager 侧边栏<br/>展示 Story 列表]
    
    C -->|用户点击| D[SET_CURRENT_STORY]
    D --> E[加载 Story 模块<br/>动态 import]
    E --> F["processCSFFile()<br/>处理 CSF 导出"]
    F --> G["normalizeStory()<br/>标准化 Story"]
    G --> H["prepareStory()<br/>准备渲染"]
    
    H --> I[执行 Loaders<br/>加载数据]
    I --> J[应用 Decorators<br/>包裹上下文]
    J --> K[调用 render<br/>渲染组件]
    K --> L[执行 Play Function<br/>交互测试]
    L --> M[STORY_RENDERED<br/>渲染完成]
```

### 关键步骤详解

#### 1. AST 索引（构建时）

Storybook 在启动时 **不会执行** Story 文件，而是通过 AST（抽象语法树）分析来提取 Story 列表：

```
story-file.tsx → AST 解析 → 提取 export 名称 → 生成索引
```

**为什么用 AST？**
- 速度快：不需要执行代码
- 安全：一个文件报错不影响其他文件
- 轻量：只需要标题和导出名

#### 2. prepareStory（渲染时）

```mermaid
graph LR
    A[Story 配置] --> B[合并 Args<br/>Story + Meta + Project]
    B --> C[合并 Parameters]
    C --> D[组合 Decorators]
    D --> E[组合 Loaders]
    E --> F[设置 beforeEach]
    F --> G[包装 Play Function]
    G --> H[返回可渲染的 Story]
```

---

## 3.6 构建流程

### 开发模式（Dev）

```mermaid
sequenceDiagram
    participant U as 用户
    participant CS as Core Server
    participant BV as Builder (Vite)
    participant M as Manager
    participant P as Preview
    
    U->>CS: yarn storybook
    CS->>CS: 加载 main.ts 配置
    CS->>CS: 解析 Presets
    CS->>BV: 启动 Vite Dev Server
    BV->>BV: 构建 Preview 入口
    CS->>CS: 构建 Manager
    CS->>U: 打开浏览器
    U->>M: 加载 Manager SPA
    M->>P: 加载 Preview iframe
    P->>P: 热更新 (HMR)
```

### 静态构建（Build）

```bash
npx storybook build
```

生成静态文件，可部署到任何静态服务器。

---

## 3.7 Preset 系统

Preset 是 Storybook 的 **配置组合机制**，类似于 Babel 的 preset 概念。

### 工作原理

```mermaid
graph TD
    A[用户配置<br/>main.ts] --> B[Framework Preset<br/>react-vite]
    B --> C[Builder Preset<br/>builder-vite]
    B --> D[Renderer Preset<br/>react]
    C --> E[Core Preset<br/>内置配置]
    D --> E
    
    E --> F[最终合并配置]
```

每个 Preset 可以提供：
- **配置修改函数**（如 `viteFinal`、`webpackFinal`）
- **Addon 列表**
- **Story 文件路径**
- **静态资源目录**

### 配置合并策略

```ts
// Framework preset (react-vite) 示例
export const viteFinal = async (config, options) => {
  // 添加 React Docgen 插件
  config.plugins.push(reactDocgen());
  return config;
};

export const core = {
  builder: '@storybook/builder-vite',
  renderer: '@storybook/react',
};
```

---

## 3.8 核心模块详解

### 核心包内部结构

```
code/core/src/
├── core-server/      # 开发服务器 & 静态构建
├── builder-manager/  # Manager 构建器
├── manager/          # Manager UI（React）
├── manager-api/      # Manager 状态管理 API
├── preview/          # Preview 运行时
├── preview-api/      # Preview API（Hooks、Store）
├── channels/         # 通信层
├── core-events/      # 事件定义
├── csf/              # CSF 格式工具
├── csf-tools/        # CSF AST 工具
├── theming/          # 主题系统
├── components/       # UI 组件库
├── types/            # TypeScript 类型定义
├── router/           # 路由管理
├── cli/              # CLI 命令
├── common/           # 共享工具函数
├── test/             # 测试工具（expect, userEvent）
├── instrumenter/     # 代码插桩（测试 stepping）
└── telemetry/        # 遥测收集
```

### 模块依赖关系

```mermaid
graph BT
    types[types] --> csf[csf]
    csf --> csf-tools[csf-tools]
    
    channels[channels] --> core-events[core-events]
    
    types --> preview-api[preview-api]
    channels --> preview-api
    csf --> preview-api
    preview-api --> preview[preview]
    
    types --> manager-api[manager-api]
    channels --> manager-api
    manager-api --> manager[manager]
    
    preview --> core-server[core-server]
    manager --> core-server
    
    theming[theming] --> components[components]
    components --> manager
    
    test[test] --> instrumenter[instrumenter]
    instrumenter --> preview-api
```

---

## 3.9 小结与下一步

### 本章要点

- ✅ Storybook 采用 **Manager + Preview 分离架构**，通过 iframe 实现样式和脚本隔离
- ✅ **Channel 机制** 支持 PostMessage 和 WebSocket 两种传输方式，实现双向事件通信
- ✅ **三层抽象**（Renderer → Builder → Framework）让 Storybook 支持 14+ 种框架组合
- ✅ **Story 处理流水线**：AST 索引 → 模块加载 → CSF 处理 → 准备渲染 → 执行
- ✅ **Preset 系统** 实现配置的层级组合和继承
- ✅ 核心包采用模块化设计，依赖关系清晰

### 下一步

👉 [第四章：源码深入](./04-source-code-deep-dive.md) — 分析关键代码实现、设计模式和设计决策背后的原因
