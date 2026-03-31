# 📄 第四章：组件文档（Component Documentation）

> 本章介绍如何使用 Storybook 创建和维护高质量的组件文档，包括自动文档生成和 MDX 自定义文档。

---

## 4.1 Storybook 的文档理念

### "活文档"（Living Documentation）

传统文档容易过时，因为它与代码是分离的。Storybook 的文档理念是：

```mermaid
graph LR
    subgraph "传统文档"
        A1[设计稿] --> A2[文档<br/>Confluence/Wiki]
        A3[代码] -.->|手动同步| A2
    end
    
    subgraph "Storybook 活文档"
        B1[组件代码] --> B2[Story 文件]
        B2 --> B3[自动生成文档]
        B1 -->|TypeScript 类型| B3
    end
    
    style A2 fill:#ffcdd2
    style B3 fill:#c8e6c9
```

| 特性 | 传统文档 | Storybook 文档 |
|------|---------|---------------|
| 数据来源 | 手动编写 | 代码自动提取 |
| 时效性 | 容易过时 | 与代码同步 |
| 交互性 | 静态截图 | 可交互演示 |
| Props 文档 | 手动维护 | TypeScript 类型自动提取 |
| 状态展示 | 有限截图 | 所有 Story 自动展示 |

---

## 4.2 自动文档生成（Autodocs）

### 启用 Autodocs

只需在 Meta 中添加 `autodocs` 标签：

```tsx
const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],  // 🎯 启用自动文档
};
```

### 自动生成的文档包含

```
┌──────────────────────────────────────────────┐
│ 📄 Button                                     │
│                                                │
│ ┌────────────────────────────────────────────┐ │
│ │         Primary Story（主要展示）            │ │
│ │     ┌────────────┐                          │ │
│ │     │  Click me  │                          │ │
│ │     └────────────┘                          │ │
│ └────────────────────────────────────────────┘ │
│                                                │
│ 📋 Description                                 │
│ 这是一个通用的按钮组件，支持多种变体和大小。     │
│                                                │
│ 📊 Props Table                                 │
│ ┌──────────┬──────────┬──────────┬──────────┐  │
│ │ Name     │ Type     │ Default  │ Desc     │  │
│ ├──────────┼──────────┼──────────┼──────────┤  │
│ │ label    │ string   │ -        │ 按钮文本  │  │
│ │ primary  │ boolean  │ false    │ 是否主要  │  │
│ │ size     │ enum     │ 'medium' │ 按钮大小  │  │
│ │ onClick  │ function │ -        │ 点击事件  │  │
│ └──────────┴──────────┴──────────┴──────────┘  │
│                                                │
│ 🎭 Stories                                     │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│ │ Primary  │ │Secondary │ │ Large    │         │
│ └──────────┘ └──────────┘ └──────────┘         │
└──────────────────────────────────────────────────┘
```

### Props 文档自动提取

Storybook 从 TypeScript 类型中自动提取 Props 文档：

```tsx
export interface ButtonProps {
  /** 按钮显示的文本内容 */
  label: string;
  
  /** 是否为主要按钮样式 */
  primary?: boolean;
  
  /** 按钮的大小变体 */
  size?: 'small' | 'medium' | 'large';
  
  /** 点击按钮时触发的回调函数 */
  onClick?: () => void;
}
```

**注释即文档**：TypeScript 的 JSDoc 注释（`/** */`）会自动成为 Props 表格中的描述文字。

---

## 4.3 MDX 自定义文档

### 什么是 MDX？

**MDX** = Markdown + JSX。它让你在 Markdown 文档中嵌入 React 组件。

### 基本用法

```mdx
{/* Button.mdx */}
import { Meta, Story, Canvas, Controls } from '@storybook/blocks';
import * as ButtonStories from './Button.stories';

<Meta of={ButtonStories} />

# Button 按钮

按钮用于触发一个操作。

## 设计规范

- 主要操作使用 **Primary** 样式
- 次要操作使用 **Secondary** 样式
- 每个页面最多一个 Primary 按钮

## 基本用法

<Canvas of={ButtonStories.Primary} />

## 所有变体

<Canvas of={ButtonStories.Primary} />
<Canvas of={ButtonStories.Secondary} />
<Canvas of={ButtonStories.Large} />
<Canvas of={ButtonStories.Small} />

## Props

<Controls />
```

### MDX 文档组件

| 组件 | 用途 |
|------|------|
| `<Meta>` | 关联 Story 文件 |
| `<Canvas>` | 嵌入 Story 预览（含代码） |
| `<Story>` | 嵌入 Story 预览（不含代码） |
| `<Controls>` | 展示 Props 控制面板 |
| `<ArgTypes>` | 展示 Props 表格 |
| `<Source>` | 展示源代码 |
| `<Description>` | 展示组件描述 |

---

## 4.4 编写高质量组件文档

### 文档结构模板

一个好的组件文档应包含：

```markdown
# 组件名称

> 一句话描述组件的用途

## 设计规范
- 何时使用这个组件
- 何时不使用这个组件
- 设计决策和原因

## 基本用法
(展示最常见的使用方式)

## 变体
(展示所有视觉变体)

## 状态
(展示所有状态：默认、悬停、禁用、加载等)

## 尺寸
(展示不同尺寸变体)

## 无障碍
(无障碍相关注意事项)

## Do's and Don'ts
(正确和错误的使用方式)
```

### Do's and Don'ts 示例

```mdx
## ✅ 推荐用法

- 每个页面只使用一个 Primary 按钮
- 按钮文案使用动词开头（如"提交"、"保存"）
- 图标按钮必须有 aria-label

## ❌ 不推荐用法

- 不要在同一行放超过 3 个按钮
- 不要将按钮用作链接（使用 `<Link>` 代替）
- 不要在按钮中放置大段文字
```

---

## 4.5 文档的组织方式

### 按功能分类

```
📁 Getting Started        ← 入门指南
  └── 📄 Introduction
  └── 📄 Installation

📁 Design Tokens          ← 设计 Token
  └── 📄 Colors
  └── 📄 Typography
  └── 📄 Spacing

📁 Components             ← 组件文档
  └── 📁 Atoms
       └── 📄 Button
       └── 📄 Input
  └── 📁 Molecules
       └── 📄 SearchBar
  └── 📁 Organisms
       └── 📄 Header

📁 Patterns               ← 使用模式
  └── 📄 Forms
  └── 📄 Navigation
  └── 📄 Feedback
```

### 使用 MDX 创建独立文档页

```mdx
{/* Introduction.mdx */}
import { Meta } from '@storybook/blocks';

<Meta title="Getting Started/Introduction" />

# 欢迎使用我们的设计系统

这个设计系统为我们的产品提供了统一的视觉和交互标准。

## 设计原则

1. **一致性** — 相同的模式在不同场景中保持一致
2. **可访问性** — 所有组件默认满足 WCAG 2.1 AA 标准
3. **灵活性** — 组件可以适应不同的使用场景
```

---

## 4.6 为设计师优化的文档实践

### 1. 添加设计稿链接

```tsx
const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  parameters: {
    design: {
      type: 'figma',
      url: 'https://www.figma.com/file/xxxxx/Design-System?node-id=1234',
    },
  },
};
```

### 2. 展示组件的视觉规格

```mdx
## 视觉规格

| 属性 | 值 |
|------|-----|
| 最小宽度 | 80px |
| 高度（Small） | 28px |
| 高度（Medium） | 36px |
| 高度（Large） | 44px |
| 内边距 | 12px 24px |
| 圆角 | 6px |
| 字号 | 14px |
| 字重 | 600 |
```

### 3. 色彩对照表

```mdx
## 色彩使用

| 变体 | 背景色 | 文字色 | 边框色 |
|------|--------|--------|--------|
| Primary | #1EA7FD | #FFFFFF | transparent |
| Secondary | transparent | #333333 | #E0E0E0 |
| Danger | #FF4400 | #FFFFFF | transparent |
| Disabled | #F5F5F5 | #999999 | #E0E0E0 |
```

---

## 4.7 小结与下一步

### 本章要点

- ✅ Storybook 的 **Autodocs** 可以从代码自动生成组件文档
- ✅ **MDX** 允许在 Markdown 中嵌入交互式组件预览
- ✅ 高质量文档包含：**用途、变体、状态、无障碍、Do's and Don'ts**
- ✅ 文档应按 **功能分类**，与设计系统的层级结构一致
- ✅ 可以添加 **Figma 链接、视觉规格、色彩对照** 来优化设计师体验

### 下一步

👉 [第五章：协作工作流](./05-collaboration.md) — 设计师与开发者如何通过 Storybook 高效协作
