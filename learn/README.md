# 📖 Storybook 学习教程（Learning Tutorial）

> **Storybook**: Develop, document, and test UI components in isolation.
>
> 版本：v10.x | 仓库：[storybookjs/storybook](https://github.com/storybookjs/storybook)

---

## 🌟 项目简介（What & Why）

**Storybook** 是一个用于 **独立开发、文档化和测试 UI 组件** 的开源工具。它让开发者可以在不启动完整应用的情况下，单独构建和预览每一个 UI 组件，就像为每个组件建立一个独立的"工作台"。

### 为什么需要 Storybook？

| 问题 | Storybook 的解决方案 |
|------|---------------------|
| 组件开发需要启动整个应用 | 提供隔离的开发环境 |
| 组件状态难以复现 | 通过 Story 定义每种状态 |
| 组件文档与代码脱节 | 自动生成交互式文档 |
| UI 回归测试困难 | 提供视觉测试和交互测试 |
| 设计师与开发者沟通效率低 | 提供共享的组件展示平台 |

### 一句话理解

> 把 Storybook 想象成一个 **UI 组件的百科全书**——每个组件的每种状态都是一个"词条"（Story），你可以查看、交互、测试它们。

---

## 🗺️ 学习路径地图（Learning Roadmap）

```mermaid
graph TD
    A[开始学习 Storybook] --> B{你的角色是？}
    B -->|前端开发者| C[🛠️ 前端开发者路线]
    B -->|UI 设计师| D[🎨 UI 设计师路线]
    
    C --> C1[基础篇：核心概念]
    C1 --> C2[进阶篇：架构设计]
    C2 --> C3[源码篇：深入理解]
    C3 --> C4[实战篇：最佳实践]
    C4 --> C5[扩展学习]
    
    D --> D1[基础篇：认识 Storybook]
    D1 --> D2[设计系统篇]
    D2 --> D3[主题与样式篇]
    D3 --> D4[组件文档篇]
    D4 --> D5[协作工作流篇]
    D5 --> D6[扩展学习]
```

---

## 📚 推荐学习顺序

### 🛠️ 前端开发者路线（Front-end Developer Track）

适合：有 JavaScript/TypeScript 基础的前端开发者

| 序号 | 章节 | 内容 | 难度 |
|------|------|------|------|
| 1 | [基础入门](./front-end/01-getting-started.md) | 项目解决的问题、安装、第一个 Story | ⭐ |
| 2 | [核心概念](./front-end/02-core-concepts.md) | Story、CSF、Args、Decorators、Addons | ⭐⭐ |
| 3 | [架构设计](./front-end/03-architecture.md) | 整体架构、Manager/Preview、通信机制 | ⭐⭐⭐ |
| 4 | [源码深入](./front-end/04-source-code-deep-dive.md) | 关键代码分析、设计模式、Why | ⭐⭐⭐⭐ |
| 5 | [进阶模式](./front-end/05-advanced-patterns.md) | CSF Factories、Portable Stories、测试集成 | ⭐⭐⭐⭐ |
| 6 | [实战指南](./front-end/06-practice.md) | 项目集成、常见场景、最佳实践 | ⭐⭐⭐ |
| 7 | [扩展学习](./front-end/07-further-learning.md) | 相关知识点、延伸阅读 | ⭐⭐ |

### 🎨 UI 设计师路线（UI Designer Track）

适合：关注组件设计、设计系统、设计与开发协作的 UI 设计师

| 序号 | 章节 | 内容 | 难度 |
|------|------|------|------|
| 1 | [认识 Storybook](./ui-designer/01-getting-started.md) | 什么是 Storybook、为什么设计师需要它 | ⭐ |
| 2 | [设计系统基础](./ui-designer/02-design-system.md) | 组件化思维、设计系统与 Storybook | ⭐⭐ |
| 3 | [主题与样式](./ui-designer/03-theming-and-styling.md) | 主题系统、视觉定制、响应式 | ⭐⭐ |
| 4 | [组件文档](./ui-designer/04-component-documentation.md) | 撰写组件文档、Docs 页面 | ⭐⭐⭐ |
| 5 | [协作工作流](./ui-designer/05-collaboration.md) | 设计师与开发者协作、视觉测试 | ⭐⭐⭐ |
| 6 | [扩展学习](./ui-designer/06-further-learning.md) | 设计工具集成、行业实践 | ⭐⭐ |

---

## 🎯 适合人群

### 前端开发者 👨‍💻

- **入门目标**：理解 Storybook 的核心概念，能编写 Story，使用 Controls 和 Addons
- **进阶目标**：理解架构设计，能自定义 Addon，掌握高级测试方案
- **深入目标**：读懂核心源码，理解设计模式，能参与贡献

### UI 设计师 🎨

- **入门目标**：理解 Storybook 对设计工作的价值，能浏览和使用 Storybook
- **进阶目标**：掌握设计系统管理，理解主题定制和组件文档编写
- **深入目标**：建立高效的设计-开发协作流程，推动设计系统落地

---

## 🏗️ 项目技术栈速览

| 技术 | 用途 |
|------|------|
| TypeScript | 主要开发语言 |
| React | 管理界面（Manager UI） |
| Vite / Webpack | 构建工具（Builder） |
| Emotion | CSS-in-JS 样式方案 |
| Vitest | 单元测试框架 |
| Playwright | 端到端测试 |
| Yarn Berry + NX | 包管理与构建编排 |

---

## 📁 教程文件结构

```
learn/
├── README.md                              ← 你在这里
├── front-end/                             ← 前端开发者路线
│   ├── 01-getting-started.md              ← 基础入门
│   ├── 02-core-concepts.md                ← 核心概念
│   ├── 03-architecture.md                 ← 架构设计
│   ├── 04-source-code-deep-dive.md        ← 源码解析
│   ├── 05-advanced-patterns.md            ← 进阶模式
│   ├── 06-practice.md                     ← 实战指南
│   └── 07-further-learning.md             ← 扩展学习
└── ui-designer/                           ← UI 设计师路线
    ├── 01-getting-started.md              ← 认识 Storybook
    ├── 02-design-system.md                ← 设计系统基础
    ├── 03-theming-and-styling.md          ← 主题与样式
    ├── 04-component-documentation.md      ← 组件文档
    ├── 05-collaboration.md                ← 协作工作流
    └── 06-further-learning.md             ← 扩展学习
```

---

> 💡 **建议**：按照推荐顺序学习，每章完成后尝试动手实践。遇到问题可以参考 [官方文档](https://storybook.js.org/docs) 或 [GitHub Discussions](https://github.com/storybookjs/storybook/discussions)。
