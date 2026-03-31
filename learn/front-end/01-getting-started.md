# 🚀 第一章：基础入门（Getting Started）

> 本章帮助你理解 Storybook 解决了什么问题，并快速上手编写第一个 Story。

---

## 1.1 Storybook 解决了什么问题？

### 传统 UI 开发的痛点

想象你正在开发一个电商网站的"商品卡片"组件。传统方式下：

1. **启动整个应用** → 只为了看一个按钮的样式
2. **构造测试数据** → 需要准备商品数据、用户状态、网络请求
3. **复现边界状态** → 加载中、报错、空列表...手动一个个触发
4. **文档维护** → 代码更新后文档容易过时
5. **团队协作** → 设计师说"这个间距不对"，需要本地启动项目才能看

### Storybook 的解决方式

```mermaid
graph LR
    A[组件源码] --> B[Story 定义]
    B --> C[Storybook UI]
    C --> D[独立预览]
    C --> E[交互测试]
    C --> F[自动文档]
    C --> G[视觉回归]
```

Storybook 提供了一个 **独立于应用运行的 UI 开发环境**。你只需为组件定义不同的使用场景（Story），Storybook 就能：

- ✅ 独立渲染每个组件（无需启动整个应用）
- ✅ 展示组件的所有状态变体
- ✅ 提供交互式控制面板（Controls）
- ✅ 自动生成组件文档
- ✅ 集成视觉和交互测试

### 类比理解

> 🏠 如果你的应用是一栋大楼，那每个组件就是一块砖。Storybook 就是 **建材展厅**——让你在不建大楼的情况下，单独检查每块砖的质量、颜色和规格。

---

## 1.2 核心术语速览

在深入之前，先了解几个关键概念：

| 术语 | 英文 | 含义 |
|------|------|------|
| Story | Story | 组件的一个"使用场景"，描述组件在特定状态下的渲染结果 |
| CSF | Component Story Format | Storybook 的 Story 文件格式标准 |
| Args | Arguments | 传给组件的参数（Props），可以在 UI 中动态修改 |
| Decorator | Decorator | 包裹 Story 的高阶组件，用于添加上下文（主题、路由等） |
| Addon | Addon | 扩展 Storybook 功能的插件（Controls、Docs、A11y 等） |
| Manager | Manager | Storybook 的外部界面（侧边栏、工具栏、面板） |
| Preview | Preview | 组件渲染的区域（iframe 内） |

---

## 1.3 快速上手

### 在现有项目中安装

```bash
# 在你的项目根目录运行
npx storybook@latest init
```

这个命令会：
1. 检测你的项目框架（React、Vue、Angular 等）
2. 安装必要的依赖
3. 创建 `.storybook/` 配置目录
4. 生成示例 Story 文件

### 启动 Storybook

```bash
npm run storybook
```

默认在 `http://localhost:6006` 打开 Storybook UI。

### 目录结构

安装后，你的项目中会多出以下文件：

```
your-project/
├── .storybook/
│   ├── main.ts          # 主配置（插件、Story 文件路径等）
│   ├── preview.ts       # 预览配置（全局装饰器、参数等）
│   └── manager.ts       # 管理界面配置（可选）
└── src/
    └── components/
        └── Button/
            ├── Button.tsx
            └── Button.stories.tsx   # Story 文件
```

---

## 1.4 编写第一个 Story

### 组件代码

```tsx
// src/components/Button/Button.tsx
import React from 'react';

export interface ButtonProps {
  /** 按钮文本 */
  label: string;
  /** 是否为主要按钮 */
  primary?: boolean;
  /** 按钮大小 */
  size?: 'small' | 'medium' | 'large';
  /** 点击事件处理 */
  onClick?: () => void;
}

export const Button = ({ label, primary = false, size = 'medium', onClick }: ButtonProps) => {
  return (
    <button
      className={`btn btn-${size} ${primary ? 'btn-primary' : 'btn-secondary'}`}
      onClick={onClick}
    >
      {label}
    </button>
  );
};
```

### Story 文件（CSF 格式）

```tsx
// src/components/Button/Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

// 👇 Meta 描述组件的基本信息
const meta: Meta<typeof Button> = {
  title: 'Components/Button',      // 在侧边栏中的路径
  component: Button,                // 关联的组件
  tags: ['autodocs'],               // 自动生成文档页
  argTypes: {
    onClick: { action: 'clicked' }, // 记录点击事件
  },
};

export default meta;
type Story = StoryObj<typeof meta>;

// 👇 每个 export 就是一个 Story（使用场景）
export const Primary: Story = {
  args: {
    primary: true,
    label: '主要按钮',
  },
};

export const Secondary: Story = {
  args: {
    label: '次要按钮',
  },
};

export const Large: Story = {
  args: {
    size: 'large',
    label: '大按钮',
  },
};

export const Small: Story = {
  args: {
    size: 'small',
    label: '小按钮',
  },
};
```

### 效果说明

上面的代码会在 Storybook 中生成：

```
📁 Components
  └── 📁 Button
       ├── 📄 Primary    ← 蓝色主要按钮
       ├── 📄 Secondary  ← 灰色次要按钮
       ├── 📄 Large      ← 大尺寸按钮
       └── 📄 Small      ← 小尺寸按钮
```

每个 Story 都可以在 UI 中预览，并通过 Controls 面板动态修改 `args`（如修改 `label` 文本、切换 `primary` 状态）。

---

## 1.5 CSF 格式解析

CSF（Component Story Format）是 Storybook 定义 Story 的标准格式。它的核心原则是：

### 一个文件 = 一个组件的所有 Story

```tsx
// 默认导出 = Meta（组件的元信息）
export default {
  title: 'Components/Button',
  component: Button,
};

// 命名导出 = Story（组件的使用场景）
export const Primary = { args: { primary: true, label: 'Click' } };
export const Secondary = { args: { label: 'Click' } };
```

### CSF 的设计哲学

| 原则 | 说明 |
|------|------|
| 声明式 | 用数据（args）描述状态，而非命令式渲染 |
| 可组合 | Story 可以继承和扩展 Meta 的配置 |
| 可移植 | Story 可以在测试、文档中复用 |
| 类型安全 | TypeScript 支持完整的类型推断 |

### Args 的继承机制

```mermaid
graph TD
    A[Project Level<br/>preview.ts] -->|默认 args| B[Component Level<br/>Meta / default export]
    B -->|组件级 args| C[Story Level<br/>每个命名导出]
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e9
```

优先级从高到低：**Story > Meta > Project**

---

## 1.6 .storybook 配置文件详解

### main.ts — 主配置

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  // Story 文件路径（glob 模式）
  stories: ['../src/**/*.stories.@(ts|tsx|mdx)'],
  
  // 启用的插件
  addons: [
    '@storybook/addon-docs',
    '@storybook/addon-a11y',
  ],
  
  // 使用的框架
  framework: '@storybook/react-vite',
  
  // 启用的功能
  features: {},
  
  // 自定义 Vite 配置
  viteFinal: (config) => {
    // 修改 Vite 配置
    return config;
  },
};

export default config;
```

### preview.ts — 预览配置

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/react';

const preview: Preview = {
  // 全局参数
  parameters: {
    layout: 'centered',   // 居中布局
  },
  
  // 全局装饰器
  decorators: [
    (Story) => (
      <div style={{ padding: '1rem' }}>
        <Story />
      </div>
    ),
  ],
  
  // 全局初始 args
  initialGlobals: {
    locale: 'zh-CN',
  },
};

export default preview;
```

---

## 1.7 小结与下一步

### 本章要点

- ✅ Storybook 解决了 UI 组件**独立开发、文档化和测试**的问题
- ✅ **Story** 是 Storybook 的基本单位，描述组件的一个使用场景
- ✅ **CSF 格式**使用默认导出（Meta）和命名导出（Story）组织文件
- ✅ **Args** 是 Story 的输入数据，可在 Controls 面板中动态调整
- ✅ `.storybook/` 目录包含主配置（`main.ts`）和预览配置（`preview.ts`）

### 下一步

👉 [第二章：核心概念](./02-core-concepts.md) — 深入理解 Args、Decorators、Addons 等核心机制
