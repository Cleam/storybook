# 🤝 第五章：协作工作流（Collaboration）

> 本章介绍设计师与开发者如何通过 Storybook 建立高效的协作工作流，包括视觉测试、设计走查和持续集成。

---

## 5.1 协作模型

### 传统协作 vs Storybook 协作

```mermaid
graph TD
    subgraph "传统协作流程"
        A1[设计师: Figma 交稿] -->|标注文档| B1[开发者: 实现]
        B1 -->|截图/部署| C1[设计师: 走查]
        C1 -->|反馈清单| D1[开发者: 修改]
        D1 --> C1
    end
    
    subgraph "Storybook 协作流程"
        A2[设计师: Figma 交稿] -->|Design Token 同步| B2[开发者: 实现 + 写 Story]
        B2 --> C2[Storybook: 自动部署]
        C2 --> D2[设计师: 在 Storybook 中走查]
        D2 -->|在 Story 上评审| E2[开发者: 修改]
        C2 --> F2[自动视觉测试]
    end
    
    style C2 fill:#c8e6c9,stroke:#4caf50,stroke-width:2px
    style F2 fill:#c8e6c9,stroke:#4caf50,stroke-width:2px
```

### 核心优势

| 维度 | 传统方式 | Storybook 方式 |
|------|---------|---------------|
| 走查环境 | 需要启动完整应用 | 直接访问 Storybook URL |
| 状态覆盖 | 手动触发各种状态 | 所有状态已定义为 Story |
| 反馈方式 | 截图 + 文字描述 | 直接在 Story 上标注 |
| 回归检测 | 人工比对 | 自动视觉回归测试 |
| 文档同步 | 手动维护 | 代码即文档 |

---

## 5.2 设计走查工作流

### 完整的设计走查流程

```mermaid
graph TD
    A[开发者提交 PR] --> B[CI 自动部署 Storybook]
    B --> C[设计师收到通知]
    C --> D[设计师打开 Storybook]
    D --> E{逐个检查组件}
    E -->|通过| F[标记为 Approved]
    E -->|不通过| G[在 PR 中留下反馈]
    G --> H[开发者修改]
    H --> B
    F --> I[合并 PR]
```

### 走查检查清单

#### 第一步：视觉检查

```
□ 颜色是否与设计稿一致？
  - 背景色
  - 文字颜色
  - 边框颜色
  - 图标颜色

□ 排版是否正确？
  - 字体
  - 字号
  - 字重
  - 行高
  - 字间距

□ 间距是否正确？
  - 内边距（padding）
  - 外边距（margin）
  - 组件之间的间距

□ 形状和装饰？
  - 圆角
  - 阴影
  - 边框
```

#### 第二步：交互检查

```
□ 悬停状态（Hover）
□ 点击状态（Active/Pressed）
□ 焦点状态（Focus）
□ 过渡动画
□ 加载效果
□ 错误状态
```

#### 第三步：响应式检查

```
□ 使用 Viewport 工具检查：
  - Mobile (375px)
  - Tablet (768px)
  - Desktop (1440px)
  
□ 内容适应：
  - 长文本换行/截断
  - 图片缩放
  - 布局重排
```

#### 第四步：无障碍检查

```
□ 使用 A11y Addon 检查：
  - 颜色对比度
  - 替代文本
  - 键盘导航
  - 屏幕阅读器支持
```

---

## 5.3 视觉测试

### 什么是视觉测试？

**视觉测试（Visual Testing）** 是自动比对组件渲染结果的像素级差异，用于检测意外的视觉变化。

```mermaid
graph LR
    A[基准截图<br/>上次通过的版本] --> C{像素比对}
    B[当前截图<br/>最新代码渲染] --> C
    C -->|无差异| D[✅ 通过]
    C -->|有差异| E[⚠️ 需要审查]
    E --> F{人工判断}
    F -->|预期变更| G[更新基准]
    F -->|意外变更| H[修复代码]
```

### Chromatic 集成

[Chromatic](https://www.chromatic.com/) 是 Storybook 团队开发的视觉测试和 UI 审查平台：

```bash
# 安装
npm install chromatic --save-dev

# 运行
npx chromatic --project-token=your_token
```

**Chromatic 的工作流**：

1. **自动截图**：为每个 Story 生成截图
2. **像素比对**：与上次的基准截图比较
3. **变更检测**：高亮显示差异区域
4. **审查界面**：设计师可以在 Web 上审查变更
5. **CI 集成**：自动在 PR 中报告结果

### 视觉测试的价值

| 场景 | 无视觉测试 | 有视觉测试 |
|------|-----------|-----------|
| 修改全局 CSS | 可能破坏其他组件，难以发现 | 自动检测所有受影响的组件 |
| 升级依赖 | 样式可能变化，人工检查遗漏 | 像素级比对确保无变化 |
| 代码重构 | 担心影响视觉效果 | 自动确认无视觉回归 |
| 新增组件 | 只检查新组件 | 自动确认不影响已有组件 |

---

## 5.4 Storybook 的发布与共享

### 静态构建与部署

```bash
# 构建静态 Storybook
npx storybook build

# 生成 storybook-static/ 目录
# 可以部署到任何静态服务器
```

### 部署平台选择

| 平台 | 特点 |
|------|------|
| **Chromatic** | Storybook 官方平台，内置视觉测试 |
| **Vercel** | 自动部署，PR 预览 |
| **Netlify** | 简单配置，PR 预览 |
| **GitHub Pages** | 免费，适合开源项目 |

### CI/CD 集成示例

```yaml
# .github/workflows/storybook.yml
name: Storybook
on:
  pull_request:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx storybook build
      - name: Deploy to Chromatic
        run: npx chromatic --auto-accept-changes
```

---

## 5.5 设计师参与开发的方式

### 1. 定义 Design Tokens

设计师可以维护一个 Token 文件，开发者直接使用：

```json
{
  "color": {
    "primary": "#1EA7FD",
    "secondary": "#585C6D",
    "success": "#66BF3C",
    "warning": "#E69D00",
    "danger": "#FF4400"
  },
  "spacing": {
    "xs": "4px",
    "sm": "8px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px"
  },
  "borderRadius": {
    "sm": "4px",
    "md": "8px",
    "lg": "16px",
    "full": "9999px"
  }
}
```

### 2. 编写 MDX 文档

设计师可以直接编写 MDX 文档，定义组件的使用规范：

```mdx
<Meta title="Guidelines/Button Usage" />

# 按钮使用指南

## 何时使用

- 触发一个操作（提交表单、打开对话框）
- 导航到另一个页面（推荐使用 Link 代替）

## 按钮层级

| 层级 | 使用场景 | 每页数量 |
|------|---------|---------|
| Primary | 页面主要操作 | 最多 1 个 |
| Secondary | 次要操作 | 不限 |
| Ghost | 辅助操作 | 不限 |

## 间距规范

- 按钮之间最小间距：8px
- 按钮与容器边缘最小间距：16px
- 按钮组使用 8px 间距
```

### 3. 审查 Story 覆盖度

设计师可以定期检查 Storybook 中的 Story 覆盖：

- ✅ 所有组件都有 Story
- ✅ 关键状态都有对应的 Story
- ✅ 响应式变体有覆盖
- ✅ 无障碍检查通过

---

## 5.6 协作最佳实践

### 1. 建立共同语言

| 设计中的说法 | 开发中的对应 |
|-------------|-------------|
| 组件 | Component |
| 变体 | Variant / Story |
| 状态 | State |
| 颜色值 | Design Token |
| 间距 | Spacing Token |
| 响应式断点 | Viewport / Breakpoint |

### 2. 定期同步会议

```
每周设计-开发同步会：
1. 审查新增/修改的组件 Story（在 Storybook 中 live demo）
2. 讨论设计 Token 变更
3. 处理视觉回归测试的异常
4. 更新组件文档
```

### 3. PR 审查流程

```mermaid
graph TD
    A[开发者提交 PR] --> B[自动部署 Preview Storybook]
    B --> C[代码审查 — 开发者]
    B --> D[设计审查 — 设计师]
    C -->|Approve| E{两者都 Approve?}
    D -->|Approve| E
    E -->|是| F[合并]
    E -->|否| G[继续修改]
```

---

## 5.7 小结与下一步

### 本章要点

- ✅ Storybook 作为设计师和开发者的 **共享协作平台**
- ✅ **设计走查工作流** 让检查更高效、更系统
- ✅ **视觉测试** 自动检测像素级变化，防止视觉回归
- ✅ Storybook 可以 **部署为静态网站**，团队共享
- ✅ 设计师可以通过 **Design Tokens、MDX 文档、Story 审查** 参与开发
- ✅ **PR 审查** 可以同时包含代码审查和设计审查

### 下一步

👉 [第六章：扩展学习](./06-further-learning.md) — 设计工具集成和行业最佳实践
