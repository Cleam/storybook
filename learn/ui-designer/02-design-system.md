# 🧱 第二章：设计系统基础（Design System）

> 本章帮助 UI 设计师理解组件化思维、设计系统的核心概念，以及如何用 Storybook 管理和展示设计系统。

---

## 2.1 什么是设计系统？

### 类比理解

> 🧱 **设计系统就像乐高积木的规则手册**。它定义了每种积木块的形状、颜色和拼接方式。有了这本手册，任何人都能用同样的积木搭出一致的作品。

### 正式定义

**设计系统（Design System）** 是一套完整的标准、组件和工具集合，用于确保产品在视觉和交互上的一致性。

```mermaid
graph TD
    subgraph "设计系统的组成"
        A[设计原则<br/>Design Principles] --> B[设计 Token<br/>Design Tokens]
        B --> C[基础组件<br/>Components]
        C --> D[组合模式<br/>Patterns]
        D --> E[页面模板<br/>Templates]
        
        F[文档<br/>Documentation] --> A & B & C & D & E
    end
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f3e5f5
    style F fill:#f5f5f5
```

### 设计系统的价值

| 价值 | 说明 |
|------|------|
| 🎯 **一致性** | 所有产品使用相同的设计语言 |
| ⚡ **效率** | 不需要每次从零设计 |
| 📏 **规范** | 减少"自由发挥"导致的混乱 |
| 🤝 **协作** | 设计师和开发者使用同一套标准 |
| 📈 **可扩展** | 新功能可以快速组装 |

---

## 2.2 设计 Token（Design Tokens）

### 什么是 Design Token？

**Design Token** 是设计决策的最小单位，用键值对表示：

```
颜色/主要色: #1EA7FD
字号/正文: 14px
间距/基础: 8px
圆角/小: 4px
阴影/卡片: 0 2px 8px rgba(0,0,0,0.1)
```

### Token 的层级

```mermaid
graph TD
    subgraph "全局 Token（Global）"
        G1["blue-500: #1EA7FD"]
        G2["gray-100: #F8F8F8"]
        G3["space-4: 16px"]
    end
    
    subgraph "语义 Token（Semantic）"
        S1["color-primary: var(blue-500)"]
        S2["color-background: var(gray-100)"]
        S3["spacing-md: var(space-4)"]
    end
    
    subgraph "组件 Token（Component）"
        C1["button-bg: var(color-primary)"]
        C2["card-bg: var(color-background)"]
        C3["card-padding: var(spacing-md)"]
    end
    
    G1 --> S1 --> C1
    G2 --> S2 --> C2
    G3 --> S3 --> C3
```

### 在 Storybook 中展示 Token

```tsx
// DesignTokens.stories.tsx
const meta = {
  title: 'Design System/Tokens',
};
export default meta;

export const Colors = () => (
  <div style={{ display: 'grid', gridTemplateColumns: 'repeat(4, 1fr)', gap: '16px' }}>
    {[
      { name: 'Primary', value: '#1EA7FD' },
      { name: 'Success', value: '#66BF3C' },
      { name: 'Warning', value: '#E69D00' },
      { name: 'Danger', value: '#FF4400' },
    ].map(color => (
      <div key={color.name} style={{ textAlign: 'center' }}>
        <div style={{
          width: 64, height: 64, borderRadius: 8,
          backgroundColor: color.value, margin: '0 auto'
        }} />
        <p>{color.name}</p>
        <code>{color.value}</code>
      </div>
    ))}
  </div>
);

export const Spacing = () => (
  <div>
    {[4, 8, 12, 16, 24, 32, 48].map(size => (
      <div key={size} style={{ display: 'flex', alignItems: 'center', marginBottom: 8 }}>
        <div style={{
          width: size, height: size,
          backgroundColor: '#1EA7FD', marginRight: 16
        }} />
        <span>{size}px</span>
      </div>
    ))}
  </div>
);
```

---

## 2.3 组件化思维

### 原子设计（Atomic Design）

原子设计是最流行的组件化设计方法论，由 Brad Frost 提出：

```mermaid
graph LR
    A[⚛️ 原子<br/>Atoms] --> B[🧬 分子<br/>Molecules]
    B --> C[🧫 有机体<br/>Organisms]
    C --> D[📐 模板<br/>Templates]
    D --> E[📄 页面<br/>Pages]
```

| 层级 | 说明 | 示例 |
|------|------|------|
| **原子** | 最小不可分割的 UI 元素 | Button、Input、Label、Icon |
| **分子** | 原子的简单组合 | SearchBar = Input + Button |
| **有机体** | 分子的复杂组合 | Header = Logo + Navigation + SearchBar |
| **模板** | 定义页面布局结构 | DashboardLayout |
| **页面** | 模板填充真实数据 | DashboardPage |

### 在 Storybook 中体现原子设计

```tsx
// Story 的 title 对应原子设计的层级
// 原子
{ title: 'Atoms/Button' }
{ title: 'Atoms/Input' }
{ title: 'Atoms/Icon' }

// 分子
{ title: 'Molecules/SearchBar' }
{ title: 'Molecules/FormField' }

// 有机体
{ title: 'Organisms/Header' }
{ title: 'Organisms/UserCard' }

// 模板
{ title: 'Templates/DashboardLayout' }

// 页面
{ title: 'Pages/Dashboard' }
```

---

## 2.4 设计系统与 Storybook 的关系

### Storybook 作为设计系统的"活文档"

```mermaid
graph LR
    subgraph "设计阶段"
        A[Figma 设计稿] --> B[Design Tokens]
        B --> C[组件规范]
    end
    
    subgraph "开发阶段"
        C --> D[React 组件]
        D --> E[Story 文件]
    end
    
    subgraph "文档阶段"
        E --> F[Storybook<br/>活文档]
        F --> G[交互式预览]
        F --> H[自动 API 文档]
        F --> I[状态变体展示]
    end
    
    style F fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
```

**传统文档 vs Storybook 活文档**

| 维度 | 传统文档（Sketch/Figma） | Storybook 活文档 |
|------|------------------------|-----------------|
| 数据来源 | 设计稿截图 | 真实代码渲染 |
| 时效性 | 容易过时 | 与代码同步 |
| 交互性 | 静态图片 | 可交互调参 |
| 完整性 | 依赖设计师维护 | 自动提取 Props |
| 协作性 | 设计师维护 | 设计+开发共同维护 |

---

## 2.5 设计系统的最佳实践

### 组件设计清单

每个组件在设计时应考虑：

#### 视觉变体（Variants）

```
Button
├── Type: primary / secondary / ghost / danger
├── Size: small / medium / large
├── State: default / hover / active / disabled / loading
└── With Icon: left / right / only
```

#### 边界情况

```
Input
├── 空状态: placeholder
├── 填写中: 正在输入
├── 已填写: 有值
├── 错误: 校验失败 + 错误信息
├── 禁用: 不可编辑
├── 长文本: 文字溢出处理
└── 多语言: 不同语言文案长度
```

### 命名规范

| 类型 | 命名方式 | 示例 |
|------|---------|------|
| 组件 | PascalCase | `UserAvatar` |
| 变体 | 描述状态/场景 | `WithLongName`、`Loading`、`Error` |
| Token | kebab-case | `color-primary`、`spacing-md` |
| 分类 | 原子设计层级 | `Atoms/`、`Molecules/` |

---

## 2.6 小结与下一步

### 本章要点

- ✅ **设计系统**是一套确保视觉和交互一致性的标准集合
- ✅ **Design Tokens** 是设计决策的最小单位（颜色、间距、字号等）
- ✅ **原子设计** 将组件从小到大分为五个层级
- ✅ Storybook 是设计系统的 **"活文档"**——真实代码渲染、可交互
- ✅ 组件设计需要考虑 **变体** 和 **边界情况**

### 下一步

👉 [第三章：主题与样式](./03-theming-and-styling.md) — 理解 Storybook 的主题系统和视觉定制
