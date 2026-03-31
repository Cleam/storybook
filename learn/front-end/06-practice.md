# 🛠️ 第六章：实战指南（Practice）

> 本章介绍如何在实际项目中使用 Storybook，包含常见场景示例和最佳实践。

---

## 6.1 项目集成方案

### React + Vite 项目

```bash
# 初始化
npx storybook@latest init

# 目录结构
my-react-app/
├── .storybook/
│   ├── main.ts
│   └── preview.ts
├── src/
│   ├── components/
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.stories.tsx
│   │   │   └── Button.test.tsx
│   │   └── Card/
│   │       ├── Card.tsx
│   │       └── Card.stories.tsx
│   └── App.tsx
└── package.json
```

### 推荐的 main.ts 配置

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  stories: ['../src/**/*.stories.@(ts|tsx|mdx)'],
  addons: [
    '@storybook/addon-docs',
    '@storybook/addon-a11y',
    '@storybook/addon-themes',
    '@storybook/addon-vitest',
  ],
  framework: '@storybook/react-vite',
  docs: {},
  typescript: {
    reactDocgen: 'react-docgen-typescript', // 提取组件 Props 文档
  },
};

export default config;
```

---

## 6.2 常见场景示例

### 场景一：表单组件

```tsx
// LoginForm.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { within, userEvent, expect } from 'storybook/test';
import { fn } from 'storybook/test';
import { LoginForm } from './LoginForm';

const meta: Meta<typeof LoginForm> = {
  title: 'Forms/LoginForm',
  component: LoginForm,
  args: {
    onSubmit: fn(),
  },
  parameters: {
    layout: 'centered',
  },
};
export default meta;
type Story = StoryObj<typeof meta>;

// 空表单
export const Empty: Story = {};

// 已填写表单
export const Filled: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    await userEvent.type(canvas.getByLabelText('邮箱'), 'user@example.com');
    await userEvent.type(canvas.getByLabelText('密码'), 'password123');
  },
};

// 提交验证
export const SubmitValidation: Story = {
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    // 不填写直接提交
    await userEvent.click(canvas.getByRole('button', { name: '登录' }));
    
    // 验证错误信息
    await expect(canvas.getByText('请输入邮箱')).toBeInTheDocument();
    
    // 填写后提交
    await userEvent.type(canvas.getByLabelText('邮箱'), 'user@example.com');
    await userEvent.type(canvas.getByLabelText('密码'), 'password123');
    await userEvent.click(canvas.getByRole('button', { name: '登录' }));
    
    // 验证 onSubmit 被调用
    await expect(args.onSubmit).toHaveBeenCalledWith({
      email: 'user@example.com',
      password: 'password123',
    });
  },
};

// 加载状态
export const Loading: Story = {
  args: {
    isLoading: true,
  },
};

// 错误状态
export const WithError: Story = {
  args: {
    error: '用户名或密码错误',
  },
};
```

### 场景二：数据列表组件

```tsx
// UserList.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { UserList } from './UserList';

const meta: Meta<typeof UserList> = {
  title: 'Data/UserList',
  component: UserList,
};
export default meta;
type Story = StoryObj<typeof meta>;

// 模拟数据
const mockUsers = [
  { id: 1, name: '张三', email: 'zhangsan@example.com', role: 'admin' },
  { id: 2, name: '李四', email: 'lisi@example.com', role: 'user' },
  { id: 3, name: '王五', email: 'wangwu@example.com', role: 'user' },
];

// 正常数据
export const Default: Story = {
  args: { users: mockUsers },
};

// 空列表
export const Empty: Story = {
  args: { users: [] },
};

// 加载中
export const Loading: Story = {
  args: { loading: true },
};

// 使用 Loaders 加载真实数据
export const WithRealData: Story = {
  loaders: [
    async () => ({
      users: await fetch('https://jsonplaceholder.typicode.com/users').then(r => r.json()),
    }),
  ],
  render: (args, { loaded: { users } }) => <UserList {...args} users={users} />,
};
```

### 场景三：带路由的页面组件

```tsx
// ProfilePage.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { MemoryRouter, Route, Routes } from 'react-router-dom';
import { ProfilePage } from './ProfilePage';

const meta: Meta<typeof ProfilePage> = {
  title: 'Pages/ProfilePage',
  component: ProfilePage,
  decorators: [
    (Story) => (
      <MemoryRouter initialEntries={['/profile/123']}>
        <Routes>
          <Route path="/profile/:id" element={<Story />} />
        </Routes>
      </MemoryRouter>
    ),
  ],
};
export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {};

export const NotFound: Story = {
  decorators: [
    (Story) => (
      <MemoryRouter initialEntries={['/profile/999']}>
        <Routes>
          <Route path="/profile/:id" element={<Story />} />
        </Routes>
      </MemoryRouter>
    ),
  ],
};
```

### 场景四：响应式组件

```tsx
// ResponsiveCard.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { ResponsiveCard } from './ResponsiveCard';

const meta: Meta<typeof ResponsiveCard> = {
  title: 'Layout/ResponsiveCard',
  component: ResponsiveCard,
  parameters: {
    viewport: {
      defaultViewport: 'responsive',
    },
  },
};
export default meta;
type Story = StoryObj<typeof meta>;

export const Desktop: Story = {
  parameters: {
    viewport: { defaultViewport: 'desktop' },
  },
};

export const Tablet: Story = {
  parameters: {
    viewport: { defaultViewport: 'tablet' },
  },
};

export const Mobile: Story = {
  parameters: {
    viewport: { defaultViewport: 'mobile1' },
  },
};
```

---

## 6.3 Story 组织最佳实践

### 目录结构

```
src/
├── components/              # 通用组件
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.stories.tsx      ← 与组件同目录
│   │   └── Button.test.tsx
│   └── Input/
│       ├── Input.tsx
│       └── Input.stories.tsx
├── features/                # 业务功能模块
│   └── auth/
│       ├── LoginForm.tsx
│       └── LoginForm.stories.tsx
└── pages/                   # 页面级组件
    └── Dashboard/
        ├── Dashboard.tsx
        └── Dashboard.stories.tsx
```

### 命名规范

```tsx
// ✅ 好的命名 — 描述状态或场景
export const Default: Story = {};
export const WithLongText: Story = {};
export const Loading: Story = {};
export const Error: Story = {};
export const Disabled: Story = {};
export const MobileViewport: Story = {};

// ❌ 不好的命名 — 含义不清
export const Test1: Story = {};
export const Story2: Story = {};
export const MyStory: Story = {};
```

### Story 的层级组织

```tsx
// 使用 '/' 分隔创建层级
const meta: Meta<typeof Button> = {
  title: 'Design System/Atoms/Button',  // 三级目录
};

// 侧边栏显示为：
// 📁 Design System
//   └── 📁 Atoms
//        └── 📁 Button
//             ├── Primary
//             └── Secondary
```

---

## 6.4 最佳实践

### 1. 组件设计原则

```tsx
// ✅ 好的实践：组件接受纯数据 Props
interface UserCardProps {
  name: string;
  avatar: string;
  role: string;
  onEdit: () => void;
}

// ❌ 不好的实践：组件自己获取数据
interface UserCardProps {
  userId: string;  // 组件内部 fetch
}
```

**原因**：纯数据 Props 的组件更容易在 Storybook 中编写 Story，因为你可以直接通过 Args 传入任何状态。

### 2. 覆盖关键状态

每个组件至少覆盖以下状态的 Story：

```tsx
export const Default: Story = {};          // 默认状态
export const Loading: Story = {};          // 加载状态
export const Empty: Story = {};            // 空状态
export const Error: Story = {};            // 错误状态
export const Disabled: Story = {};         // 禁用状态
export const WithLongContent: Story = {};  // 长内容溢出
```

### 3. 使用 Play Function 自动化交互

```tsx
// 与其手动测试，不如写成 Play Function
export const FormSubmission: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    
    // 自动化用户操作
    await userEvent.type(canvas.getByLabelText('Name'), 'John');
    await userEvent.click(canvas.getByRole('button'));
    
    // 自动验证结果
    await expect(canvas.getByText('Success!')).toBeVisible();
  },
};
```

### 4. 合理使用 Decorators

```tsx
// ✅ 全局 Decorator 用于通用上下文
// .storybook/preview.ts
export default {
  decorators: [
    withThemeProvider,    // 主题
    withI18nProvider,     // 国际化
  ],
};

// ✅ 组件级 Decorator 用于特定上下文
const meta: Meta<typeof Modal> = {
  decorators: [
    withModalRoot,       // Modal 需要的 DOM 节点
  ],
};

// ❌ 避免在 Story 级别使用复杂 Decorator
// 如果每个 Story 都需要不同的 Decorator，考虑重构组件
```

### 5. 使用 Tags 管理文档

```tsx
// 自动生成文档的组件
const meta: Meta<typeof Button> = {
  tags: ['autodocs'],   // 自动生成 Docs 页面
};

// 不需要文档的内部组件
const meta: Meta<typeof InternalHelper> = {
  tags: ['!autodocs'],  // 跳过文档生成
};
```

### 6. 团队协作规范

| 规范 | 说明 |
|------|------|
| Story 文件与组件同目录 | 方便查找和维护 |
| 每个组件至少一个 Story | 确保组件可独立预览 |
| 使用 `autodocs` 标签 | 自动生成可搜索的文档 |
| 命名规范统一 | 团队约定 Story 命名风格 |
| Play Function 覆盖关键交互 | 自动化验证交互逻辑 |
| 定期审查 Story 覆盖率 | 确保新组件都有对应 Story |

---

## 6.5 性能优化

### 减少 Story 文件体积

```tsx
// ✅ 使用 import type（不会打包到运行时）
import type { Meta, StoryObj } from '@storybook/react';

// ✅ 延迟加载大型依赖
export const WithChart: Story = {
  loaders: [
    async () => {
      const { Chart } = await import('heavy-chart-library');
      return { Chart };
    },
  ],
  render: (args, { loaded: { Chart } }) => <Chart {...args} />,
};
```

### 优化构建速度

```ts
// .storybook/main.ts
const config: StorybookConfig = {
  stories: [
    // ✅ 精确的 glob 模式
    '../src/components/**/*.stories.tsx',
    // ❌ 过于宽泛的模式
    // '../src/**/*',
  ],
};
```

---

## 6.6 小结与下一步

### 本章要点

- ✅ 掌握了**表单、列表、路由、响应式**等常见场景的 Story 编写
- ✅ 学会了 Story 的**目录组织和命名规范**
- ✅ 理解了组件设计、状态覆盖、Decorator 使用等**最佳实践**
- ✅ 了解了**性能优化**策略

### 下一步

👉 [第七章：扩展学习](./07-further-learning.md) — 相关知识点和延伸阅读
