# 🎨 第三章：主题与样式（Theming & Styling）

> 本章深入 Storybook 的主题系统，理解如何定制 Storybook 的外观以及如何展示多主题组件。

---

## 3.1 Storybook 的主题系统

### 概述

Storybook 自身的 UI 支持主题定制，同时也提供工具来展示你的组件在不同主题下的表现。

```mermaid
graph TD
    A[主题系统] --> B[Storybook UI 主题<br/>定制 Storybook 本身的外观]
    A --> C[组件主题展示<br/>展示你的组件在不同主题下的效果]
    
    style B fill:#e3f2fd
    style C fill:#fff3e0
```

### Storybook 内置主题

Storybook 提供两套内置主题：

| 主题 | 外观 | 适用场景 |
|------|------|---------|
| **Light**（默认） | 浅色背景、深色文字 | 日常使用 |
| **Dark** | 深色背景、浅色文字 | 暗色模式偏好 |

---

## 3.2 定制 Storybook UI 主题

### 创建自定义主题

```ts
// .storybook/manager.ts
import { addons } from 'storybook/manager-api';
import { create } from 'storybook/theming';

const myTheme = create({
  base: 'light',                    // 基于浅色还是深色
  
  // 品牌信息
  brandTitle: 'My Design System',
  brandUrl: 'https://example.com',
  brandImage: '/logo.svg',          // 侧边栏 Logo
  brandTarget: '_self',
  
  // 颜色
  colorPrimary: '#1EA7FD',          // 主色调
  colorSecondary: '#585C6D',        // 次要色
  
  // UI 颜色
  appBg: '#F6F9FC',                 // 应用背景
  appContentBg: '#FFFFFF',          // 内容区背景
  appBorderColor: '#E0E0E0',       // 边框颜色
  appBorderRadius: 8,               // 圆角
  
  // 排版
  fontBase: '"Inter", sans-serif',   // 正文字体
  fontCode: '"Fira Code", monospace', // 代码字体
  
  // 文字颜色
  textColor: '#333333',
  textInverseColor: '#FFFFFF',
  textMutedColor: '#999999',
  
  // 工具栏颜色
  barTextColor: '#999999',
  barSelectedColor: '#1EA7FD',
  barBg: '#FFFFFF',
  
  // 输入框
  inputBg: '#FFFFFF',
  inputBorder: '#E0E0E0',
  inputTextColor: '#333333',
  inputBorderRadius: 4,
});

addons.setConfig({
  theme: myTheme,
});
```

### 主题可定制项一览

```mermaid
graph TD
    subgraph "品牌区域"
        B1[brandTitle — 标题]
        B2[brandImage — Logo]
        B3[brandUrl — 链接]
    end
    
    subgraph "颜色系统"
        C1[colorPrimary — 主色]
        C2[colorSecondary — 次色]
        C3[appBg — 背景色]
        C4[appContentBg — 内容背景]
    end
    
    subgraph "排版系统"
        T1[fontBase — 正文字体]
        T2[fontCode — 代码字体]
        T3[textColor — 文字颜色]
    end
    
    subgraph "界面元素"
        U1[barBg — 工具栏背景]
        U2[inputBg — 输入框背景]
        U3[appBorderRadius — 圆角]
    end
```

---

## 3.3 展示组件的多主题

### 使用 Globals 切换主题

为你的组件添加主题切换功能：

```tsx
// .storybook/preview.ts
import type { Preview } from '@storybook/react';
import { ThemeProvider } from 'your-design-system';
import { lightTheme, darkTheme } from 'your-design-system/themes';

const preview: Preview = {
  initialGlobals: {
    theme: 'light',
  },
  globalTypes: {
    theme: {
      description: '组件主题',
      toolbar: {
        title: 'Theme',
        icon: 'paintbrush',
        items: [
          { value: 'light', title: '浅色模式', icon: 'sun' },
          { value: 'dark', title: '深色模式', icon: 'moon' },
        ],
        dynamicTitle: true,
      },
    },
  },
  decorators: [
    (Story, context) => {
      const theme = context.globals.theme === 'dark' ? darkTheme : lightTheme;
      return (
        <ThemeProvider theme={theme}>
          <Story />
        </ThemeProvider>
      );
    },
  ],
};
export default preview;
```

### 使用 @storybook/addon-themes

更简单的方式是使用官方主题 Addon：

```bash
npm install @storybook/addon-themes --save-dev
```

```ts
// .storybook/main.ts
const config = {
  addons: ['@storybook/addon-themes'],
};
```

```tsx
// .storybook/preview.ts
import { withThemeByClassName } from '@storybook/addon-themes';

export default {
  decorators: [
    withThemeByClassName({
      themes: {
        light: 'light-theme',
        dark: 'dark-theme',
      },
      defaultTheme: 'light',
    }),
  ],
};
```

---

## 3.4 背景与视口管理

### 自定义背景

```tsx
// .storybook/preview.ts
export default {
  parameters: {
    backgrounds: {
      default: 'light',
      values: [
        { name: 'light', value: '#FFFFFF' },
        { name: 'dark', value: '#1A1A2E' },
        { name: 'brand', value: '#1EA7FD' },
        { name: 'gray', value: '#F5F5F5' },
      ],
    },
  },
};
```

### 自定义视口

```tsx
export default {
  parameters: {
    viewport: {
      viewports: {
        iphone12: {
          name: 'iPhone 12',
          styles: { width: '390px', height: '844px' },
        },
        ipad: {
          name: 'iPad',
          styles: { width: '768px', height: '1024px' },
        },
        desktop: {
          name: 'Desktop',
          styles: { width: '1440px', height: '900px' },
        },
        ultrawide: {
          name: 'Ultrawide',
          styles: { width: '2560px', height: '1080px' },
        },
      },
    },
  },
};
```

---

## 3.5 Storybook 内部的样式架构

### Emotion CSS-in-JS

Storybook 内部使用 **Emotion** 作为样式方案：

```mermaid
graph LR
    A[Emotion] --> B[styled 组件]
    A --> C[css prop]
    A --> D[Global 样式]
    A --> E[主题注入]
    
    E --> F[ThemeProvider]
    F --> G[所有组件访问 theme]
```

### 为什么选择 Emotion？

| 特性 | 优势 |
|------|------|
| 运行时主题 | 支持动态切换主题 |
| 组件级隔离 | 样式不会泄漏到用户组件 |
| TypeScript 支持 | 完整的类型推断 |
| 性能优化 | 按需加载、缓存机制 |

### 内部组件库

Storybook 提供了一套内部 UI 组件（`storybook/components`）：

| 类别 | 组件 |
|------|------|
| 排版 | `H1-H6`、`P`、`Span`、`Code`、`A` |
| 布局 | `ActionBar`、`Card`、`ScrollArea`、`Spaced` |
| 交互 | `Badge`、`Modal`、`Placeholder` |
| 工具 | `SyntaxHighlighter`、`Link` |

---

## 3.6 设计规范的可视化检查工具

### Measure 工具

测量组件内部和之间的间距：

```
┌──────────────────────┐
│                      │
│   ┌──────────┐       │
│   │  Button  │←16px→ │
│   └──────────┘       │
│        ↕ 8px         │
│   ┌──────────┐       │
│   │  Button  │       │
│   └──────────┘       │
│                      │
└──────────────────────┘
```

### Outline 工具

显示所有元素的边界框，帮助检查对齐：

```
┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
  ┌───────────────────┐
│ │     Header        │ │
  └───────────────────┘
│ ┌───────┐ ┌────────┐ │
  │ Card  │ │  Card  │
│ └───────┘ └────────┘ │
└ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
```

### 无障碍检查（A11y Addon）

Storybook 的 a11y 插件会自动检测常见的无障碍问题：

| 检查项 | 说明 |
|--------|------|
| 颜色对比度 | 文字与背景的对比度是否满足 WCAG |
| Alt 文本 | 图片是否有替代文本 |
| ARIA 标签 | 交互元素是否有正确的 ARIA 属性 |
| 键盘导航 | 元素是否可以通过键盘访问 |
| 语义化 | 是否使用了正确的 HTML 标签 |

---

## 3.7 小结与下一步

### 本章要点

- ✅ Storybook UI 支持 **完整的主题定制**（颜色、字体、品牌）
- ✅ 使用 **Globals + Decorators** 展示组件在不同主题下的效果
- ✅ **背景和视口** 可以自定义，方便响应式检查
- ✅ Storybook 内部使用 **Emotion CSS-in-JS** 实现样式隔离
- ✅ 提供 **Measure、Outline、A11y** 等可视化检查工具

### 下一步

👉 [第四章：组件文档](./04-component-documentation.md) — 如何编写和维护组件文档
