# 🔍 第四章：源码深入（Source Code Deep Dive）

> 本章分析 Storybook 的关键源码实现、设计模式、以及"为什么这样设计"的决策思考。
>
> 📁 源码位置：`code/core/src/`

---

## 4.1 Channel 通信系统源码分析

### 核心类：Channel

**文件**：`code/core/src/channels/main.ts`

```ts
// Channel 类的核心结构（简化版）
export class Channel {
  private sender = generateRandomId();             // 随机发送者标识
  private events: Record<string, Listener[]> = {}; // 事件监听器
  private data: Record<string, any> = {};          // 最近一次事件数据缓存
  private transports: ChannelTransport[] = [];      // 传输层列表

  addListener(eventName: string, listener: Listener) {
    this.events[eventName] = this.events[eventName] || [];
    this.events[eventName].push(listener);
  }

  emit(eventName: string, ...args: any[]) {
    const event: ChannelEvent = {
      type: eventName,
      args,
      from: this.sender,   // 标识发送方
    };
    // 发送给所有传输层
    this.transports.forEach(t => t.send(event));
    // 缓存最后一次数据
    this.data[eventName] = args;
  }

  last(eventName: string) {
    return this.data[eventName]; // 获取最后一次事件数据
  }
}
```

### 设计模式：观察者模式（Observer Pattern）

Channel 实现了经典的 **观察者模式**：

```mermaid
classDiagram
    class Channel {
        -events: Map
        -transports: Transport[]
        +on(event, listener)
        +off(event, listener)
        +emit(event, ...args)
        +last(event)
    }
    
    class ChannelTransport {
        <<interface>>
        +send(event)
        +setHandler(handler)
    }
    
    class PostMessageTransport {
        -buffer: Event[]
        -connected: boolean
        +send(event)
        +setHandler(handler)
    }
    
    class WebSocketTransport {
        -socket: WebSocket
        -buffer: Event[]
        +send(event)
        +setHandler(handler)
    }
    
    Channel --> ChannelTransport
    PostMessageTransport ..|> ChannelTransport
    WebSocketTransport ..|> ChannelTransport
```

### 为什么这样设计？

**Q：为什么支持多传输层？**

A：Manager 和 Preview 的通信场景不同。同源时用 PostMessage（浏览器原生，零延迟），跨域或开发服务器场景用 WebSocket。多传输层设计让 Channel 可以同时通过多种方式发送事件，确保消息不丢失。

**Q：为什么需要事件缓冲（Buffer）？**

A：PostMessage 和 WebSocket 都有连接建立的时间窗口。在连接建立之前发出的事件会丢失，缓冲机制确保这些事件在连接建立后重新发送。

**Q：为什么要缓存 `last()` 数据？**

A：当 Addon 在 Channel 建立之后才注册监听时，可以通过 `last()` 获取错过的最近一次数据，避免状态不同步。

---

## 4.2 Preview API — Store 架构

### StoryStore：Story 状态管理中心

**文件**：`code/core/src/preview-api/modules/store/StoryStore.ts`

StoryStore 是 Preview 侧的核心状态管理类，负责管理所有 Story 的元数据和运行状态。

```mermaid
classDiagram
    class StoryStore {
        -projectAnnotations: ProjectAnnotations
        -storyIndex: StoryIndex
        -args: ArgsStore
        -globals: GlobalsStore
        +setProjectAnnotations()
        +onStoriesChanged()
        +loadStory(id): Story
        +loadCSFFileByStoryId(id)
        +getStoryContext(story): StoryContext
    }
    
    class ArgsStore {
        -argsByStoryId: Map
        +get(storyId): Args
        +update(storyId, newArgs)
        +resetToInitial(storyId)
    }
    
    class GlobalsStore {
        -globals: Globals
        +get(): Globals
        +update(newGlobals)
    }
    
    StoryStore --> ArgsStore
    StoryStore --> GlobalsStore
```

### 设计模式：策略模式（Strategy Pattern）

Story 的处理流水线使用策略模式，每个步骤都可以替换：

```ts
// prepareStory 的简化实现
function prepareStory(storyAnnotations, componentAnnotations, projectAnnotations) {
  // 1. 合并 Parameters（策略：深度合并，Story > Component > Project）
  const parameters = combineParameters(
    projectAnnotations.parameters,
    componentAnnotations.parameters,
    storyAnnotations.parameters
  );
  
  // 2. 合并 Args（策略：浅合并覆盖）
  const args = combineArgs(
    projectAnnotations.args,
    componentAnnotations.args,
    storyAnnotations.args
  );
  
  // 3. 组合 Decorators（策略：内到外包裹）
  const decoratedStory = decorateStory(
    storyAnnotations.render,
    [
      ...storyAnnotations.decorators,
      ...componentAnnotations.decorators,
      ...projectAnnotations.decorators,
    ]
  );
  
  // 4. 组合 Loaders（策略：Project → Component → Story 顺序执行）
  const loaders = [
    ...projectAnnotations.loaders,
    ...componentAnnotations.loaders,
    ...storyAnnotations.loaders,
  ];
  
  return { parameters, args, decoratedStory, loaders };
}
```

### 为什么这样设计？

**Q：为什么 Parameters 深度合并，而 Args 浅合并？**

A：Parameters 通常是配置对象（如 `{ docs: { description: '...' } }`），深度合并可以让用户只覆盖需要修改的部分。而 Args 是组件的 Props，通常是扁平的键值对，浅合并更直观且避免意外的深层覆盖。

**Q：为什么 Decorators 的执行顺序是 Story → Component → Project？**

A：这符合"最具体的先执行"原则。Story 级别的 Decorator 最贴近组件，可以做最精细的控制；Project 级别的 Decorator 最外层，提供最通用的上下文。这就像穿衣服——先穿内衣（Story），再穿外套（Project）。

---

## 4.3 CSF 处理管线

### processCSFFile — 核心处理函数

**文件**：`code/core/src/preview-api/modules/store/csf/processCSFFile.ts`

```ts
// 简化的处理流程
function processCSFFile(fileExports, importPath, title) {
  // 1. 提取默认导出作为 Meta
  const { default: defaultExport, ...namedExports } = fileExports;
  const meta = normalizeComponentAnnotations(defaultExport, title, importPath);
  
  // 2. 过滤命名导出为 Story
  const stories = Object.entries(namedExports)
    .filter(([key]) => isExportStory(key, meta))  // 检查 includeStories/excludeStories
    .map(([key, storyExport]) => {
      // 检测 CSF4 Factory Story
      if (isStory(storyExport)) {
        return normalizeStory(key, storyExport, meta);
      }
      return normalizeStory(key, storyExport, meta);
    });
  
  // 3. 验证配置合法性
  validateNoDisallowedParameters(meta);
  
  return { meta, stories };
}
```

### ID 生成算法

```ts
// code/core/src/csf/index.ts
export function toId(kind: string, name?: string): string {
  // 'Components/Button' + 'Primary' → 'components-button--primary'
  const baseId = sanitize(kind);       // 清理非法字符
  if (name) {
    const storyId = sanitize(name);
    return `${baseId}--${storyId}`;    // 用 '--' 分隔
  }
  return baseId;
}
```

**为什么用 `--` 分隔？**

因为 `--` 在合法标识符中极少出现，可以明确区分组件路径和 Story 名称，同时保持 URL 友好。

---

## 4.4 Preview 渲染引擎

### PreviewWithSelection — 渲染入口

**文件**：`code/core/src/preview-api/modules/preview-web/PreviewWithSelection.ts`

```mermaid
sequenceDiagram
    participant M as Manager
    participant P as PreviewWithSelection
    participant SS as StoryStore
    participant WV as WebView
    
    M->>P: SET_CURRENT_STORY { storyId }
    P->>SS: loadStory(storyId)
    SS->>SS: 加载 CSF 文件（动态 import）
    SS->>SS: processCSFFile()
    SS->>SS: prepareStory()
    SS-->>P: 返回准备好的 Story
    
    P->>P: 执行 Loaders
    P->>P: 计算 StoryContext
    P->>WV: renderToCanvas(story, context)
    WV->>WV: 渲染到 DOM
    P->>P: 执行 Play Function
    P->>M: STORY_RENDERED
```

### 渲染阶段（Render Phases）

Story 的渲染过程被分为多个阶段，通过 `STORY_RENDER_PHASE_CHANGED` 事件通知 Manager：

```ts
type RenderPhase =
  | 'preparing'    // 准备阶段：加载模块、准备 Story
  | 'loading'      // 加载阶段：执行 Loaders
  | 'rendering'    // 渲染阶段：渲染组件
  | 'playing'      // 交互阶段：执行 Play Function
  | 'played'       // 完成阶段：Play Function 执行完毕
  | 'completed'    // 全部完成
  | 'aborted'      // 已取消
  | 'errored';     // 出错
```

### 取消机制（AbortSignal）

```ts
// 每次渲染创建一个 AbortController
const abortController = new AbortController();
const { signal } = abortController;

// 新 Story 选中时，取消当前渲染
onSetCurrentStory(() => {
  abortController.abort();  // 取消进行中的 Loaders、Play Functions
});

// 在 Loaders 和 Play Functions 中检查
async function runLoaders(loaders, context) {
  for (const loader of loaders) {
    if (context.abortSignal.aborted) return;  // 及时退出
    await loader(context);
  }
}
```

**为什么需要取消机制？**

用户可能在一个 Story 还在加载数据或执行 Play Function 时快速切换到另一个 Story。没有取消机制，旧 Story 的副作用（如网络请求、DOM 操作）可能会干扰新 Story 的渲染。

---

## 4.5 Addon 系统的设计

### Addon 注册机制

```mermaid
graph TD
    A[Addon 包] --> B[manager.ts<br/>Manager 侧注册]
    A --> C[preview.ts<br/>Preview 侧注册]
    
    B --> D[注册 Panel]
    B --> E[注册 Toolbar]
    B --> F[注册 Tab]
    
    C --> G[提供 Decorators]
    C --> H[提供 ArgTypes Enhancers]
    C --> I[提供 Loaders]
    
    D & E & F -.->|Channel 事件| G & H & I
```

### Addon 的四种扩展点

| 扩展点 | 位置 | 用途 |
|--------|------|------|
| Panel | Manager | 添加面板（如 Controls、Actions） |
| Toolbar | Manager | 添加工具栏按钮（如主题切换） |
| Tab | Manager | 添加文档标签页 |
| Decorator | Preview | 包裹组件渲染 |

### 设计模式：插件模式（Plugin Pattern）

Addon 使用统一的注册 API：

```ts
// Manager 侧注册示例
import { addons, types } from 'storybook/manager-api';

addons.register('my-addon', (api) => {
  addons.add('my-addon/panel', {
    type: types.PANEL,
    title: 'My Panel',
    render: ({ active }) => active ? <MyPanel api={api} /> : null,
  });
});
```

---

## 4.6 AST 索引机制

### 为什么使用 AST 而非运行时索引？

**文件**：`code/core/src/csf-tools/`

传统方式需要执行所有 Story 文件来获取列表，但这有严重问题：

| 问题 | 说明 |
|------|------|
| 速度慢 | 需要编译和执行所有文件 |
| 不稳定 | 一个文件报错会影响整个列表 |
| 副作用 | 执行代码可能有意外效果 |

Storybook 的解决方案：**不执行代码，只解析 AST**。

```mermaid
graph LR
    A[Story 文件] -->|Babel/ESM 解析| B[AST 树]
    B -->|提取默认导出| C[获取 title]
    B -->|提取命名导出| D[获取 Story 名称列表]
    C --> E[生成 Story Index]
    D --> E
    E --> F[Manager 侧边栏]
```

### StoryIndexGenerator

```ts
class StoryIndexGenerator {
  // 监听文件变化
  async watchFiles() {
    // 监听 stories glob 匹配的文件
    // 文件新增/修改/删除时重新索引
  }
  
  // 为单个文件生成索引
  async indexFile(absolutePath) {
    const source = await readFile(absolutePath);
    // 使用 CSF Tools 解析 AST
    const csf = loadCsf(source, { fileName: absolutePath });
    return csf.indexInputs;  // 返回 Story ID 和标题
  }
  
  // 生成完整索引
  async getIndex() {
    // 合并所有文件的索引
    // 返回 { v: 5, entries: { [storyId]: StoryIndexEntry } }
  }
}
```

---

## 4.7 Theming 系统实现

### 基于 Emotion 的主题系统

**文件**：`code/core/src/theming/`

```ts
// 核心：增强版 Emotion
import { styled as emotionStyled, ThemeProvider } from '@emotion/react';

// 类型增强：自动注入 StorybookTheme
type InterpolationEnhanced<T> = Interpolation<T & { theme: StorybookTheme }>;

// 使用 @emotion/styled 但增强了类型
export const styled = emotionStyled;
```

### 主题创建

```ts
// code/core/src/theming/create.ts
export function create(vars: ThemeVars, rest?: Rest): StorybookTheme {
  return {
    ...light,         // 默认浅色主题
    ...vars,          // 用户覆盖
    ...rest,          // 额外配置
    barBg: vars.barBg || (vars.base === 'dark' ? darkTheme.barBg : light.barBg),
    // ...更多智能默认值
  };
}
```

### 设计模式：默认值覆盖（Default Override Pattern）

```mermaid
graph TD
    A[内置主题<br/>light / dark] -->|作为基础| B[create 函数]
    C[用户配置<br/>ThemeVars] -->|覆盖部分值| B
    B --> D[最终主题对象<br/>StorybookTheme]
    D --> E[ThemeProvider<br/>注入组件树]
```

**为什么选择 Emotion？**

- 运行时主题切换支持
- CSS-in-JS 类型安全
- 组件级样式隔离
- 与 React 生态良好集成

---

## 4.8 关键设计模式总结

| 设计模式 | 应用位置 | 目的 |
|----------|----------|------|
| **观察者模式** | Channel 通信 | 解耦 Manager 和 Preview |
| **策略模式** | Story 处理管线 | 灵活的配置合并策略 |
| **插件模式** | Addon 系统 | 可扩展的功能注册 |
| **工厂模式** | CSF Factories | 类型安全的 Story 创建 |
| **中间件模式** | Decorators | 可组合的组件包裹 |
| **默认值覆盖** | Theming、Parameters | 渐进式自定义 |
| **缓冲/缓存** | Channel、Store | 处理异步和时序问题 |
| **发布-订阅** | Core Events | 模块间解耦通信 |
| **组合模式** | composeConfigs | 多层配置的合并 |

---

## 4.9 小结与下一步

### 本章要点

- ✅ **Channel** 使用观察者模式 + 多传输层实现灵活的跨框架通信
- ✅ **StoryStore** 通过策略模式实现多层配置的合并
- ✅ **CSF 处理管线** 将 Story 文件转化为可渲染的对象
- ✅ **Preview 渲染引擎** 支持阶段化渲染和 AbortSignal 取消
- ✅ **AST 索引** 避免执行代码，提升速度和稳定性
- ✅ **Theming** 基于 Emotion 实现类型安全的主题系统

### 下一步

👉 [第五章：进阶模式](./05-advanced-patterns.md) — CSF Factories、Portable Stories、测试集成等高级用法
