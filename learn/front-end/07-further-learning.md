# 📚 第七章：扩展学习（Further Learning）

> 本章提供相关知识点和延伸阅读，帮助你在更广泛的领域中应用 Storybook 的设计思想。

---

## 7.1 相关知识点

### 组件驱动开发（Component-Driven Development, CDD）

Storybook 是 CDD 方法论的核心工具。CDD 的核心理念：

```mermaid
graph BT
    A[原子组件<br/>Button, Input, Icon] --> B[分子组件<br/>SearchBar, FormField]
    B --> C[有机组件<br/>LoginForm, UserCard]
    C --> D[模板<br/>DashboardLayout]
    D --> E[页面<br/>HomePage]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f3e5f5
```

**从小到大构建**：先完成最小的组件，再组合成更大的组件，最终构建完整页面。

### 设计系统（Design System）

Storybook 天然适合作为设计系统的开发和展示平台：

| 设计系统层级 | 对应 Storybook 实践 |
|-------------|-------------------|
| 设计 Token | Globals + 主题变量 |
| 原子组件 | 基础组件 Story |
| 组合组件 | 复合组件 Story |
| 页面模板 | 页面级 Story |
| 文档 | Docs Addon + MDX |

### Atomic Design（原子设计）

Brad Frost 的原子设计方法论与 Storybook 的 Story 组织方式完美契合：

```
📁 Atoms/          → Button, Input, Label
📁 Molecules/      → SearchBar, FormGroup
📁 Organisms/      → Header, Sidebar
📁 Templates/      → DashboardLayout
📁 Pages/          → HomePage
```

---

## 7.2 相关技术深入

### CSF（Component Story Format）

CSF 是一个独立的开放标准，不仅限于 Storybook：

- **CSF 1.0**：函数式 Story
- **CSF 2.0**：对象式 Story + Args
- **CSF 3.0**：类型增强 + Play Functions
- **CSF 4.0**（最新）：Factory 模式 + 完整类型推断

```tsx
// CSF 3.0 — 当前主流
export const Primary: StoryObj = {
  args: { label: 'Click' },
  play: async ({ canvasElement }) => { /* ... */ },
};

// CSF 4.0 — 新一代（Factory 模式）
const meta = config.meta({ component: Button });
export const Primary = meta.story({ args: { label: 'Click' } });
```

### Testing Library

Storybook 内置了 Testing Library 的完整工具链：

- `@testing-library/dom` — DOM 查询
- `@testing-library/user-event` — 用户交互模拟
- `@testing-library/jest-dom` — DOM 断言扩展

### Vitest

Storybook 使用 Vitest 作为默认测试运行器：

- `expect` — 断言 API
- `fn()` — Mock 函数
- `vi.spyOn()` — 方法监听

---

## 7.3 设计模式延伸阅读

### 在 Storybook 源码中使用的设计模式

| 模式 | Storybook 中的应用 | 延伸学习 |
|------|-------------------|----------|
| 观察者模式 | Channel 通信系统 | EventEmitter、RxJS |
| 策略模式 | 配置合并策略 | 函数式组合、管道模式 |
| 工厂模式 | CSF Factories | 抽象工厂、Builder 模式 |
| 插件模式 | Addon 系统 | Webpack Plugin、Babel Plugin |
| 中间件模式 | Decorators 链 | Express Middleware、Redux Middleware |
| 代理模式 | Instrumenter | ES Proxy、AOP |
| 门面模式 | Framework 包 | API Gateway、BFF |
| 组合模式 | composeConfigs | React Composition、HOC |

### 推荐阅读

| 书籍/资源 | 相关性 |
|-----------|--------|
| 《Design Patterns》GOF | 理解 Storybook 源码中的经典模式 |
| 《Clean Architecture》 | 理解分层架构（Manager/Preview） |
| 《Building Design Systems》 | 设计系统实践 |
| 《Atomic Design》Brad Frost | 组件化设计方法论 |
| Testing Library Docs | 深入测试工具链 |

---

## 7.4 社区与生态

### 官方资源

| 资源 | 链接 |
|------|------|
| 官方文档 | [storybook.js.org/docs](https://storybook.js.org/docs) |
| GitHub 仓库 | [github.com/storybookjs/storybook](https://github.com/storybookjs/storybook) |
| Discord 社区 | [discord.gg/storybook](https://discord.gg/storybook) |
| Storybook Blog | [storybook.js.org/blog](https://storybook.js.org/blog) |
| 视频教程 | [storybook.js.org/tutorials](https://storybook.js.org/tutorials) |

### 常用第三方 Addon

| Addon | 功能 |
|-------|------|
| `storybook-addon-designs` | Figma 设计稿嵌入 |
| `storybook-dark-mode` | 暗色模式切换 |
| `storybook-addon-pseudo-states` | CSS 伪状态展示 |
| `msw-storybook-addon` | API Mock（MSW） |
| `@chromatic-com/storybook` | 视觉回归测试 |

### 集成工具

| 工具 | 用途 |
|------|------|
| Chromatic | 视觉测试和 UI 审查平台 |
| Figma | 设计稿与组件对照 |
| Playwright | E2E 测试集成 |
| MSW | API Mock 层 |
| Vitest | 单元测试集成 |

---

## 7.5 参与贡献

### 贡献方式

| 方式 | 说明 |
|------|------|
| 🐛 报告 Bug | GitHub Issues |
| 📝 改进文档 | docs/ 目录 |
| 🔌 开发 Addon | 发布到 npm |
| 🛠️ 提交代码 | CONTRIBUTING.md |
| 💬 帮助他人 | Discord / Discussions |

### 开发环境搭建

```bash
# 1. Fork 并克隆仓库
git clone https://github.com/your-username/storybook.git
cd storybook

# 2. 安装依赖
yarn

# 3. 编译
yarn nx run-many -t compile

# 4. 启动内部 Storybook
cd code && yarn storybook:ui

# 5. 运行测试
yarn test
```

### Monorepo 导航指南

| 目录 | 内容 |
|------|------|
| `code/core/src/` | 核心功能 |
| `code/addons/` | 官方 Addon |
| `code/renderers/` | 框架渲染器 |
| `code/frameworks/` | 框架集成 |
| `code/builders/` | 构建器 |
| `docs/` | 文档 |
| `scripts/` | 构建脚本 |

---

## 7.6 学习路径回顾

```mermaid
graph LR
    A[基础入门] --> B[核心概念]
    B --> C[架构设计]
    C --> D[源码深入]
    D --> E[进阶模式]
    E --> F[实战指南]
    F --> G[扩展学习]
    
    style A fill:#e8f5e9
    style B fill:#c8e6c9
    style C fill:#fff3e0
    style D fill:#ffe0b2
    style E fill:#e3f2fd
    style F fill:#bbdefb
    style G fill:#f3e5f5
```

### 你已经学到了

| 章节 | 关键收获 |
|------|----------|
| 第一章 | Storybook 解决的问题、CSF 格式、第一个 Story |
| 第二章 | Args、Decorators、Parameters、Play Functions、Addons |
| 第三章 | Manager/Preview 架构、Channel 通信、三层抽象 |
| 第四章 | 源码级理解：通信系统、Store 架构、设计模式 |
| 第五章 | CSF Factories、Portable Stories、测试集成 |
| 第六章 | 常见场景实战、最佳实践、性能优化 |
| 第七章 | 设计系统、CDD 方法论、社区生态 |

### 下一步建议

1. **实践**：在自己的项目中集成 Storybook
2. **贡献**：为 Storybook 仓库提交 PR
3. **分享**：写博客、做分享，传播组件化开发理念
4. **深入**：阅读更多源码，理解框架设计思想

---

> 🎉 恭喜完成前端开发者学习路线！如果你也对 UI 设计方面感兴趣，可以浏览 [UI 设计师路线](../ui-designer/01-getting-started.md)。
