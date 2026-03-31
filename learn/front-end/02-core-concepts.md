# 🧩 第二章：核心概念（Core Concepts）

> 本章深入理解 Storybook 的核心机制：Args、Decorators、Parameters、Loaders、Addons、Play functions。

---

## 2.1 Args（参数系统）

### 什么是 Args？

**Args** 是 Storybook 中用于描述组件输入（Props）的数据对象。它是 Story 和组件之间的桥梁。

```mermaid
graph LR
    A[Args 定义] --> B[Controls 面板]
    A --> C[组件 Props]
    B -->|用户修改| A
    A -->|传递| C
    C --> D[渲染结果]
```

### 类比理解

> 🎛️ 如果组件是一台机器，Args 就是机器的**控制面板上的旋钮和开关**。每个 Args 属性对应一个旋钮，转动旋钮就能改变机器的行为。

### Args 的三层定义

```tsx
// 1️⃣ 项目级别（preview.ts）—— 所有组件生效
export default {
  args: {
    theme: 'light',
  },
};

// 2️⃣ 组件级别（Meta）—— 该组件的所有 Story 生效
const meta: Meta<typeof Button> = {
  component: Button,
  args: {
    size: 'medium',     // 所有 Button Story 的默认 size
  },
};

// 3️⃣ Story 级别 —— 仅当前 Story 生效
export const Primary: Story = {
  args: {
    primary: true,      // 覆盖默认值
    label: '点击我',
  },
};
```

### ArgTypes — 控制参数的 UI 行为

`argTypes` 让你控制 Args 在 Controls 面板中的展示方式：

```tsx
const meta: Meta<typeof Button> = {
  component: Button,
  argTypes: {
    // 自定义控件类型
    size: {
      control: { type: 'select' },
      options: ['small', 'medium', 'large'],
      description: '按钮大小',
      table: {
        defaultValue: { summary: 'medium' },
      },
    },
    // 隐藏某个参数
    onClick: {
      table: { disable: true },
    },
    // 记录事件
    onChange: {
      action: 'changed',
    },
  },
};
```

### Args 映射（Mapping）

对于复杂类型的 Args，可以使用映射：

```tsx
const meta: Meta<typeof IconButton> = {
  component: IconButton,
  argTypes: {
    icon: {
      options: ['arrow', 'check', 'close'],
      mapping: {
        arrow: <ArrowIcon />,
        check: <CheckIcon />,
        close: <CloseIcon />,
      },
      control: { type: 'select' },
    },
  },
};
```

---

## 2.2 Decorators（装饰器）

### 什么是 Decorator？

**Decorator** 是包裹 Story 的高阶组件（HOC），用于为 Story 提供额外的上下文环境。

### 类比理解

> 🖼️ 如果 Story 是一幅画，Decorator 就是**画框**。画框不改变画的内容，但提供了展示所需的背景和边框。你可以叠加多个画框（Decorator 可以嵌套）。

### 使用场景

```tsx
// 场景一：添加布局容器
export const WithPadding: Story = {
  decorators: [
    (Story) => (
      <div style={{ padding: '3rem' }}>
        <Story />
      </div>
    ),
  ],
};

// 场景二：提供 Context Provider
const meta: Meta<typeof UserProfile> = {
  component: UserProfile,
  decorators: [
    (Story) => (
      <AuthProvider>
        <Story />
      </AuthProvider>
    ),
  ],
};

// 场景三：全局装饰器（preview.ts）
// .storybook/preview.ts
export default {
  decorators: [
    (Story) => (
      <ThemeProvider theme={defaultTheme}>
        <Story />
      </ThemeProvider>
    ),
  ],
};
```

### Decorator 执行顺序

```mermaid
graph TD
    A[全局 Decorator<br/>preview.ts] --> B[组件级 Decorator<br/>Meta]
    B --> C[Story 级 Decorator<br/>Story]
    C --> D[组件渲染]
    
    style A fill:#e3f2fd
    style B fill:#fff8e1
    style C fill:#e8f5e9
    style D fill:#fce4ec
```

**外到内**：全局 → 组件 → Story → 组件

Decorator 的执行顺序就像洋葱模型——最外层的全局 Decorator 最先包裹，最内层的 Story Decorator 最后包裹，组件在最内部。

---

## 2.3 Parameters（参数配置）

### 什么是 Parameters？

**Parameters** 是关于 Story 的元数据，用于控制 Storybook 功能和 Addon 的行为。与 Args 不同，Parameters 不传递给组件，而是传递给 Storybook 和 Addon。

### 类比理解

> 📋 如果 Args 是"组件的控制面板"，那 Parameters 就是"展厅的配置单"——决定灯光怎么打、背景用什么色、标签怎么写。

### 常用 Parameters

```tsx
const meta: Meta<typeof Button> = {
  component: Button,
  parameters: {
    // 控制布局方式
    layout: 'centered',        // 'centered' | 'fullscreen' | 'padded'
    
    // 控制 Docs 行为
    docs: {
      description: {
        component: '这是一个通用按钮组件',
      },
    },
    
    // 控制背景色
    backgrounds: {
      default: 'light',
      values: [
        { name: 'light', value: '#ffffff' },
        { name: 'dark', value: '#333333' },
      ],
    },
    
    // 控制视口
    viewport: {
      defaultViewport: 'mobile1',
    },
  },
};
```

---

## 2.4 Loaders（数据加载器）

### 什么是 Loaders？

**Loaders** 是在 Story 渲染之前执行的异步函数，用于获取渲染所需的数据。

### 使用场景

```tsx
export const WithUserData: Story = {
  loaders: [
    async () => {
      const response = await fetch('/api/user/1');
      const user = await response.json();
      return { user };
    },
  ],
  render: (args, { loaded: { user } }) => (
    <UserProfile {...args} user={user} />
  ),
};
```

### Loaders 执行顺序

```mermaid
sequenceDiagram
    participant S as Storybook
    participant L as Loaders
    participant D as Decorators
    participant C as Component
    
    S->>L: 1. 执行 Loaders（获取数据）
    L-->>S: 返回 loaded 数据
    S->>D: 2. 应用 Decorators
    D->>C: 3. 渲染组件
```

**Project Loaders → Component Loaders → Story Loaders → Decorators → Render**

---

## 2.5 Play Functions（交互函数）

### 什么是 Play Function？

**Play Function** 是在 Story 渲染后自动执行的交互脚本，用于模拟用户操作和验证行为。

### 类比理解

> 🎬 如果 Story 是舞台上的场景，Play Function 就是**彩排的脚本**——自动执行"点击按钮"、"输入文字"等操作，然后检查结果是否正确。

### 基本用法

```tsx
import { within, userEvent, expect } from 'storybook/test';

export const FilledForm: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    
    // 模拟用户输入
    await userEvent.type(canvas.getByLabelText('用户名'), 'john_doe');
    await userEvent.type(canvas.getByLabelText('密码'), 'password123');
    
    // 模拟点击
    await userEvent.click(canvas.getByRole('button', { name: '登录' }));
    
    // 验证结果
    await expect(canvas.getByText('登录成功')).toBeInTheDocument();
  },
};
```

### 测试工具

Storybook 内置了完整的测试工具链：

| 工具 | 来源 | 用途 |
|------|------|------|
| `within` | Testing Library | 查询 DOM 元素 |
| `userEvent` | Testing Library | 模拟用户交互 |
| `expect` | Vitest | 断言验证 |
| `fn()` | Vitest | 创建 mock 函数 |

```tsx
import { fn, expect } from 'storybook/test';

const meta: Meta<typeof Button> = {
  component: Button,
  args: {
    onClick: fn(),  // 创建可追踪的 mock 函数
  },
};

export const ClickTest: Story = {
  play: async ({ args, canvasElement }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole('button'));
    
    // 验证 onClick 被调用
    await expect(args.onClick).toHaveBeenCalledOnce();
  },
};
```

---

## 2.6 Addons（插件系统）

### 什么是 Addons？

**Addons** 是扩展 Storybook 功能的插件。它们可以添加面板（Panel）、工具栏按钮（Toolbar）、文档标签页（Tab）等。

### 官方核心 Addons

| Addon | 功能 | 说明 |
|-------|------|------|
| `@storybook/addon-docs` | 📄 文档 | 自动生成组件文档页 |
| `@storybook/addon-a11y` | ♿ 无障碍 | 检测无障碍问题 |
| `@storybook/addon-links` | 🔗 链接 | 在 Story 之间导航 |
| `@storybook/addon-themes` | 🎨 主题 | 切换主题 |
| `@storybook/addon-vitest` | 🧪 测试 | Vitest 集成测试 |
| `@storybook/addon-onboarding` | 📘 引导 | 新手引导 |

### Addon 的架构位置

```mermaid
graph TD
    A[Storybook Core] --> B[Manager UI]
    A --> C[Preview iframe]
    
    B --> D[Addon Panel]
    B --> E[Addon Toolbar]
    B --> F[Addon Tab]
    
    C --> G[Addon Decorators]
    C --> H[Addon Parameters]
    
    D & E & F -.->|Channel 通信| G & H
```

Addons 可以在 Manager 侧（面板、工具栏）和 Preview 侧（装饰器、参数）同时存在，通过 Channel 机制进行双向通信。

### 安装和配置 Addon

```bash
# 安装
npm install @storybook/addon-a11y --save-dev
```

```ts
// .storybook/main.ts
const config: StorybookConfig = {
  addons: [
    '@storybook/addon-docs',
    '@storybook/addon-a11y',
  ],
};
```

---

## 2.7 Globals（全局变量）

### 什么是 Globals？

**Globals** 是跨所有 Story 共享的全局变量，常用于主题切换、语言切换等场景。

```tsx
// .storybook/preview.ts
export default {
  initialGlobals: {
    locale: 'zh-CN',
    theme: 'light',
  },
  globalTypes: {
    locale: {
      description: '国际化语言',
      toolbar: {
        title: 'Locale',
        icon: 'globe',
        items: ['zh-CN', 'en-US', 'ja-JP'],
        dynamicTitle: true,
      },
    },
  },
};
```

### Globals vs Args

| 特性 | Args | Globals |
|------|------|---------|
| 作用范围 | 单个 Story | 所有 Story |
| 传递目标 | 组件 Props | Decorators / Addons |
| 使用场景 | 组件属性 | 主题、语言等环境变量 |
| UI 控制 | Controls 面板 | 工具栏 |

---

## 2.8 Tags（标签系统）

### 什么是 Tags？

**Tags** 是附加在 Story 或 Meta 上的标签，用于控制 Storybook 的行为（如是否生成文档、是否出现在侧边栏）。

```tsx
const meta: Meta<typeof Button> = {
  component: Button,
  tags: ['autodocs'],    // 自动生成文档页
};

export const Internal: Story = {
  tags: ['!dev'],        // 在开发模式下隐藏
};
```

### 常用 Tags

| Tag | 说明 |
|-----|------|
| `autodocs` | 自动为该组件生成文档页 |
| `!dev` | 在开发模式下隐藏 |
| `!autodocs` | 禁用自动文档 |
| `!test` | 不参与测试 |

### Tag 的合并机制

Tags 使用 **加法 + 否定** 的合并策略：

```tsx
// Meta 级别
tags: ['autodocs', 'stable']

// Story 级别
tags: ['!autodocs']  // "!" 前缀表示移除

// 最终结果：['stable']  —— autodocs 被移除了
```

---

## 2.9 概念关系总览

```mermaid
graph TD
    subgraph "Story 定义层"
        M[Meta<br/>组件元信息] --> S1[Story 1]
        M --> S2[Story 2]
        M --> S3[Story N]
    end
    
    subgraph "配置层"
        A[Args<br/>组件输入] --> S1
        P[Parameters<br/>功能配置] --> S1
        D[Decorators<br/>上下文包裹] --> S1
        L[Loaders<br/>数据加载] --> S1
        T[Tags<br/>行为标签] --> S1
    end
    
    subgraph "交互层"
        PF[Play Function<br/>交互脚本] --> S1
        G[Globals<br/>全局变量] --> D
    end
    
    subgraph "展示层"
        AD[Addons<br/>功能扩展] --> CT[Controls 面板]
        AD --> DC[Docs 文档]
        AD --> TB[Toolbar 工具栏]
    end
    
    S1 --> R[渲染结果]
```

---

## 2.10 小结与下一步

### 本章要点

- ✅ **Args** 是组件的输入参数，支持三层定义和 Controls 面板交互
- ✅ **Decorators** 包裹 Story 提供上下文，按"全局→组件→Story"执行
- ✅ **Parameters** 配置 Storybook 和 Addon 的行为，不传递给组件
- ✅ **Loaders** 在渲染前加载异步数据
- ✅ **Play Functions** 自动执行交互脚本并验证行为
- ✅ **Addons** 扩展 Storybook 功能，可在 Manager 和 Preview 两侧运行
- ✅ **Globals** 跨 Story 共享全局变量
- ✅ **Tags** 控制 Story 的行为标签

### 下一步

👉 [第三章：架构设计](./03-architecture.md) — 理解 Storybook 的整体架构、Manager/Preview 分离、通信机制
