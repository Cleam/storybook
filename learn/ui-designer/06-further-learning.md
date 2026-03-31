# 📚 第六章：扩展学习（Further Learning for Designers）

> 本章提供设计工具集成、行业最佳实践和延伸阅读资源。

---

## 6.1 设计工具集成

### Figma ↔ Storybook

#### 1. 在 Storybook 中嵌入 Figma 设计稿

使用 `storybook-addon-designs` 插件：

```bash
npm install storybook-addon-designs --save-dev
```

```ts
// .storybook/main.ts
const config = {
  addons: ['storybook-addon-designs'],
};
```

```tsx
// Button.stories.tsx
export const Primary: Story = {
  parameters: {
    design: {
      type: 'figma',
      url: 'https://www.figma.com/file/xxx/Design?node-id=123',
    },
  },
};
```

**效果**：在 Storybook 的 Design 面板中直接查看 Figma 设计稿，方便与实现效果对比。

#### 2. Figma 插件查看 Storybook

使用 Storybook 的 Figma 插件，可以在 Figma 中直接查看对应的 Storybook Story。

### Design Token 同步工具

| 工具 | 功能 |
|------|------|
| **Style Dictionary** | 将 Design Token 转换为多平台格式（CSS、JS、iOS、Android） |
| **Tokens Studio** | Figma 插件，将 Figma 样式导出为 Token |
| **Theo** | Salesforce 的 Token 转换工具 |

```mermaid
graph LR
    A[Figma 样式] -->|Tokens Studio| B[Design Tokens<br/>JSON]
    B -->|Style Dictionary| C[CSS Variables]
    B -->|Style Dictionary| D[JS Constants]
    B -->|Style Dictionary| E[iOS/Android]
    C --> F[Storybook<br/>组件使用 Token]
```

---

## 6.2 行业最佳实践案例

### 知名设计系统

| 设计系统 | 公司 | Storybook |
|----------|------|-----------|
| Material UI | Google | ✅ 使用 Storybook |
| Ant Design | 蚂蚁金服 | ✅ 独立文档站 |
| Atlassian Design | Atlassian | ✅ 使用 Storybook |
| Carbon | IBM | ✅ 使用 Storybook |
| Polaris | Shopify | ✅ 使用 Storybook |
| Primer | GitHub | ✅ 使用 Storybook |

### 设计系统的成熟度模型

```mermaid
graph LR
    A[Level 1<br/>组件库] --> B[Level 2<br/>设计系统]
    B --> C[Level 3<br/>平台化]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
```

| 级别 | 特征 | Storybook 角色 |
|------|------|---------------|
| **L1 组件库** | 一组可复用的 UI 组件 | 组件预览和文档 |
| **L2 设计系统** | 组件 + Token + 规范 + 工具 | 活文档 + 视觉测试 |
| **L3 平台化** | 多团队共享 + 自动化 + 指标 | 中心化文档 + CI/CD |

---

## 6.3 设计师的技术提升建议

### 了解基础前端知识

作为一名与开发者紧密协作的设计师，以下知识会大大提升效率：

| 知识点 | 为什么有用 |
|--------|-----------|
| HTML 语义化 | 理解组件的 DOM 结构 |
| CSS 盒模型 | 理解 padding、margin、border |
| Flexbox / Grid | 理解组件的布局方式 |
| CSS 变量 | 理解 Design Token 的实现方式 |
| TypeScript 基础 | 理解 Props 类型定义 |
| Git 基础 | 参与代码审查和 PR 流程 |

### 推荐学习路径

```mermaid
graph TD
    A[理解 Storybook<br/>本教程] --> B[学习 HTML/CSS 基础]
    B --> C[理解组件化<br/>React/Vue 基础]
    C --> D[学习 Design Token]
    D --> E[掌握 Git/GitHub 协作]
    E --> F[参与设计系统维护]
    
    style A fill:#e8f5e9
    style F fill:#c8e6c9
```

---

## 6.4 相关资源汇总

### 官方资源

| 资源 | 说明 |
|------|------|
| [Storybook 官方文档](https://storybook.js.org/docs) | 最全面的使用指南 |
| [Storybook 教程](https://storybook.js.org/tutorials) | 交互式学习教程 |
| [Component Driven](https://componentdriven.org) | 组件驱动开发方法论 |
| [Chromatic](https://www.chromatic.com) | 视觉测试和 UI 审查 |

### 设计系统相关

| 资源 | 说明 |
|------|------|
| [Design Systems Handbook](https://www.designbetter.co/design-systems-handbook) | 设计系统实践指南 |
| [Atomic Design](https://atomicdesign.bradfrost.com/) | 原子设计方法论 |
| [Design Tokens W3C](https://design-tokens.github.io/community-group/) | Design Token 规范 |
| [Style Dictionary](https://amzn.github.io/style-dictionary) | Token 转换工具 |

### 书籍推荐

| 书籍 | 相关性 |
|------|--------|
| 《Atomic Design》Brad Frost | 组件化设计方法论 |
| 《Design Systems》Alla Kholmatova | 设计系统构建指南 |
| 《Refactoring UI》Adam Wathan | UI 设计实用技巧 |
| 《Don't Make Me Think》Steve Krug | 用户体验基础 |

### 工具推荐

| 工具 | 用途 |
|------|------|
| Figma | UI 设计 |
| Storybook | 组件开发和文档 |
| Chromatic | 视觉测试 |
| Tokens Studio | Figma Token 管理 |
| Style Dictionary | Token 转换 |
| Contrast | 颜色对比度检查 |

---

## 6.5 学习路径回顾

```mermaid
graph LR
    A[认识 Storybook] --> B[设计系统基础]
    B --> C[主题与样式]
    C --> D[组件文档]
    D --> E[协作工作流]
    E --> F[扩展学习]
    
    style A fill:#e8f5e9
    style B fill:#c8e6c9
    style C fill:#fff3e0
    style D fill:#ffe0b2
    style E fill:#e3f2fd
    style F fill:#bbdefb
```

### 你已经学到了

| 章节 | 关键收获 |
|------|----------|
| 第一章 | Storybook 对设计师的价值、界面操作、设计走查清单 |
| 第二章 | 设计系统概念、Design Token、原子设计 |
| 第三章 | Storybook 主题定制、多主题展示、可视化检查工具 |
| 第四章 | 自动文档生成、MDX 文档、组件文档编写规范 |
| 第五章 | 设计走查工作流、视觉测试、PR 审查流程 |
| 第六章 | 工具集成、行业实践、学习资源 |

### 下一步建议

1. **实践**：在你的团队中推动使用 Storybook
2. **建立规范**：定义组件文档的标准模板
3. **自动化**：集成 Chromatic 进行视觉测试
4. **知识分享**：在团队中分享设计系统最佳实践
5. **持续学习**：关注 Storybook 官方博客了解最新功能

---

> 🎉 恭喜完成 UI 设计师学习路线！如果你想深入了解技术实现，也可以浏览 [前端开发者路线](../front-end/01-getting-started.md)。
