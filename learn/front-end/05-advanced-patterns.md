# ⚡ 第五章：进阶模式（Advanced Patterns）

> 本章介绍 Storybook 的高级功能和模式：CSF Factories、Portable Stories、测试集成、自定义 Addon 开发。

---

## 5.1 CSF Factories（CSF 工厂函数）

### 什么是 CSF Factories？

CSF Factories 是 Storybook 的新一代 Story 定义方式，提供 **更强的类型安全和更好的 IDE 支持**。

### 传统 CSF vs CSF Factories

```tsx
// ❌ 传统 CSF — 类型需要手动声明
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  component: Button,
};
export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: { label: 'Click me', primary: true },
};
```

```tsx
// ✅ CSF Factories — 类型自动推断
import { config } from '#.storybook/preview';
import { Button } from './Button';

const meta = config.meta({ component: Button });

export const Primary = meta.story({
  args: { label: 'Click me', primary: true },
});
```

### 工作原理

```mermaid
graph TD
    A[definePreview] -->|创建| B[Preview 实例]
    B -->|.meta 方法| C[Meta 实例]
    C -->|.story 方法| D[Story 实例]
    
    B -.-|包含| E[全局 Decorators]
    B -.-|包含| F[全局 Parameters]
    C -.-|包含| G[组件信息]
    C -.-|包含| H[组件级配置]
    D -.-|包含| I[Story 级配置]
    
    style D fill:#e8f5e9
```

### 源码分析

```ts
// code/core/src/csf/csf-factories.ts（简化）
export function definePreview(config) {
  return {
    ...config,
    meta(metaConfig) {
      return defineMeta({
        ...config,      // 继承全局配置
        ...metaConfig,  // 覆盖为组件配置
      });
    },
  };
}

function defineMeta(metaConfig) {
  return {
    ...metaConfig,
    isStory: false,
    isMeta: true,
    story(storyConfig) {
      return {
        ...storyConfig,
        isStory: true,       // 标记为 Story
        _meta: metaConfig,    // 引用 Meta
      };
    },
  };
}
```

### 为什么引入 CSF Factories？

| 问题 | CSF Factories 的解决 |
|------|---------------------|
| `Meta<typeof Component>` 冗长 | `config.meta({ component })` 自动推断 |
| Story 类型需要 `StoryObj<typeof meta>` | `.story()` 返回正确类型 |
| 默认导出和类型声明重复 | 链式调用消除重复 |
| IDE 补全不完整 | 工厂方法提供完整补全 |

---

## 5.2 Portable Stories（可移植 Story）

### 什么是 Portable Stories？

Portable Stories 让你在 **Storybook 之外**（如 Vitest、Playwright、Jest）复用 Story 定义进行测试。

### 类比理解

> 📦 Story 就像乐高积木的"说明书"。Portable Stories 让你可以把说明书带出展厅，在任何地方用它搭建同样的模型。

### 使用方式

#### 在 Vitest 中测试单个 Story

```tsx
// Button.test.tsx
import { composeStory } from 'storybook/preview-api';
import * as stories from './Button.stories';

const Primary = composeStory(stories.Primary, stories.default);

test('renders primary button', () => {
  const { getByRole } = render(<Primary />);
  expect(getByRole('button')).toHaveTextContent('Click me');
});

test('runs play function', async () => {
  const { container } = render(<Primary />);
  await Primary.play({ canvasElement: container });
});
```

#### 批量组合所有 Story

```tsx
import { composeStories } from 'storybook/preview-api';
import * as stories from './Button.stories';

const { Primary, Secondary, Large } = composeStories(stories);

test('all variants render correctly', () => {
  for (const [name, Story] of Object.entries({ Primary, Secondary, Large })) {
    const { container } = render(<Story />);
    expect(container).not.toBeEmptyDOMElement();
  }
});
```

### 工作原理

```mermaid
graph LR
    A[Story 文件] -->|composeStory| B[Composed Story]
    B --> C[包含 Args]
    B --> D[包含 Decorators]
    B --> E[包含 Loaders]
    B --> F[包含 Play Function]
    B --> G["可直接 render()"]
```

`composeStory` 会执行完整的 Story 准备流程（合并 Args、应用 Decorators、执行 Loaders），返回一个可以直接渲染的 React 组件。

---

## 5.3 测试集成

### Storybook 的测试哲学

```mermaid
graph TD
    A[编写 Story] --> B[在 Storybook 中预览]
    A --> C[在 Vitest 中单元测试]
    A --> D[在 Playwright 中 E2E 测试]
    A --> E[在 Chromatic 中视觉测试]
    
    style A fill:#fff3e0
    style B fill:#e8f5e9
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f3e5f5
```

> 🎯 核心理念：**Story 是测试的单一来源**。编写一次 Story，在多个测试环境中复用。

### Vitest 集成（@storybook/addon-vitest）

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import { storybookTest } from '@storybook/addon-vitest/vitest-plugin';

export default defineConfig({
  plugins: [
    storybookTest(),
  ],
  test: {
    setupFiles: ['./vitest.setup.ts'],
  },
});
```

### Playwright 集成

```ts
// playwright.config.ts
import { createPlaywrightTest } from 'storybook/preview-api';

const test = createPlaywrightTest({
  // Storybook 配置
});

test('Button - Primary', async ({ page, story }) => {
  await story.goto('components-button--primary');
  await expect(page.getByRole('button')).toBeVisible();
});
```

### 测试工具链

```ts
// storybook/test 提供的工具
import { expect, fn, within, userEvent } from 'storybook/test';

// expect — Vitest 兼容的断言库
expect(value).toBe(expected);
expect(element).toBeInTheDocument();

// fn — 创建可追踪的 mock 函数
const onClick = fn();
expect(onClick).toHaveBeenCalledOnce();

// within — Testing Library 的 DOM 查询
const canvas = within(canvasElement);
canvas.getByRole('button');

// userEvent — 模拟用户交互
await userEvent.click(button);
await userEvent.type(input, 'hello');
```

### Instrumenter（代码插桩）

Storybook 的 `instrumenter` 模块对测试工具进行了包装，实现了：

```mermaid
graph LR
    A[userEvent.click] -->|Instrumenter 拦截| B[记录操作步骤]
    B --> C[Storybook UI 显示步骤]
    B --> D[实际执行操作]
    
    style B fill:#fff3e0
```

每个测试操作都被记录，可以在 Storybook 的 Interactions 面板中 **逐步回放和调试**。

---

## 5.4 自定义 Addon 开发

### Addon 结构

一个 Addon 包通常包含：

```
my-addon/
├── src/
│   ├── manager.tsx    # Manager 侧代码（面板、工具栏）
│   ├── preview.ts     # Preview 侧代码（装饰器）
│   ├── preset.ts      # Preset 配置
│   └── constants.ts   # 共享常量
├── package.json
└── README.md
```

### Manager 侧：添加面板

```tsx
// src/manager.tsx
import React from 'react';
import { addons, types } from 'storybook/manager-api';
import { useChannel } from 'storybook/manager-api';
import { ADDON_ID, PANEL_ID, EVENT_NAME } from './constants';

function MyPanel() {
  const [data, setData] = React.useState(null);
  
  // 监听来自 Preview 的事件
  useChannel({
    [EVENT_NAME]: (newData) => {
      setData(newData);
    },
  });
  
  return <div>收到的数据: {JSON.stringify(data)}</div>;
}

addons.register(ADDON_ID, () => {
  addons.add(PANEL_ID, {
    type: types.PANEL,
    title: 'My Addon',
    render: ({ active }) => (active ? <MyPanel /> : null),
  });
});
```

### Preview 侧：添加装饰器

```tsx
// src/preview.ts
import { useChannel } from 'storybook/preview-api';
import { EVENT_NAME } from './constants';

export const decorators = [
  (Story, context) => {
    // 向 Manager 发送事件
    const emit = useChannel({});
    
    React.useEffect(() => {
      emit(EVENT_NAME, { storyId: context.id, args: context.args });
    }, [context.args]);
    
    return <Story />;
  },
];
```

### Preset 配置

```ts
// src/preset.ts
export const managerEntries = [require.resolve('./manager')];

export const decorators = [
  // 可以在这里导出 decorators
];
```

---

## 5.5 UniversalStore（通用状态存储）

### 实验性功能

UniversalStore 是一个跨 Manager 和 Preview 的共享状态存储：

```ts
import { experimental_UniversalStore } from 'storybook/manager-api';

// 创建或获取一个全局 Store
const statusStore = experimental_UniversalStore.create({
  id: 'my-addon-status',
  initialState: { running: false, results: [] },
});

// 订阅状态变化
statusStore.subscribe((state) => {
  console.log('状态更新:', state);
});

// 更新状态
statusStore.setState({ running: true });
```

### 设计用途

UniversalStore 主要用于需要在 Manager 和 Preview 之间同步状态的场景，如：

- 测试运行状态
- Addon 面板与 Preview 装饰器共享数据
- 跨 Story 的持久状态

---

## 5.6 框架适配器开发

### 创建自定义 Renderer

如果你需要为一个新的 UI 框架创建 Storybook 支持：

```ts
// 渲染器入口
export function renderToCanvas(
  { storyFn, showMain, showError, forceRemount },
  canvasElement
) {
  // 1. 执行 story 函数获取渲染结果
  const element = storyFn();
  
  // 2. 将结果挂载到 DOM
  if (forceRemount) {
    // 完全重新挂载
    unmount(canvasElement);
  }
  mount(element, canvasElement);
  
  showMain();
  
  // 3. 返回清理函数
  return () => {
    unmount(canvasElement);
  };
}
```

### 三层适配

```mermaid
graph TD
    A[你的 UI 框架] --> B[创建 Renderer<br/>实现 renderToCanvas]
    B --> C[选择 Builder<br/>Vite 或 Webpack]
    B --> D[创建 Framework 包<br/>组合 Renderer + Builder]
    D --> E[用户安装使用]
```

---

## 5.7 小结与下一步

### 本章要点

- ✅ **CSF Factories** 提供更强的类型推断和更简洁的 API
- ✅ **Portable Stories** 让 Story 可以在 Storybook 之外的测试环境中复用
- ✅ **测试集成** 支持 Vitest、Playwright 等多种测试框架
- ✅ **自定义 Addon** 可以在 Manager 和 Preview 两侧扩展功能
- ✅ **UniversalStore** 提供跨 Manager/Preview 的状态同步
- ✅ **框架适配器** 通过 Renderer + Builder + Framework 三层实现

### 下一步

👉 [第六章：实战指南](./06-practice.md) — 项目集成、常见场景和最佳实践
