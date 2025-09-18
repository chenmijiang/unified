# data() 方法详解

<cite>
**本文档中引用的文件**   
- [lib/index.js](file://lib/index.js)
- [index.d.ts](file://index.d.ts)
- [test/data.js](file://test/data.js)
- [test/freeze.js](file://test/freeze.js)
</cite>

## 目录
1. [简介](#简介)
2. [核心功能](#核心功能)
3. [四种重载形式](#四种重载形式)
4. [内部机制](#内部机制)
5. [冻结状态限制](#冻结状态限制)
6. [跨插件数据共享示例](#跨插件数据共享示例)
7. [TypeScript 类型扩展](#typescript-类型扩展)
8. [结论](#结论)

## 简介
`data()` 方法是 unified 处理器中用于管理共享数据的核心机制。它允许在不同插件之间传递配置信息和状态数据，为整个处理流程提供统一的数据存储空间。该方法通过 `this.namespace` 对象实现数据持久化，并受到处理器冻结状态的严格约束。

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)

## 核心功能
`data()` 方法作为处理器的共享数据存储中心，主要承担以下职责：
- 存储跨插件共享的配置信息（如 HTML 自闭合标签列表）
- 提供统一的数据访问接口
- 支持多种数据操作模式
- 确保数据一致性与类型安全

该方法的设计理念是让多个插件能够基于相同的上下文进行协作，避免重复配置和信息孤岛问题。

**Section sources**
- [lib/index.js](file://lib/index.js#L567-L589)

## 四种重载形式
`data()` 方法提供了四种不同的调用方式以满足各种使用场景：

### 无参调用：获取完整数据对象
当不传递任何参数时，返回当前处理器的完整数据对象。

```js
processor.data() // => { settings: { ... } }
```

**Section sources**
- [lib/index.js](file://lib/index.js#L587-L589)

### 单参数调用（键名）：获取指定值
传入一个字符串键名，返回对应的数据值。如果键不存在，则返回 `undefined`。

```js
processor.data('htmlVoidElements') // => ['area', 'base', 'br', ...]
```

**Section sources**
- [lib/index.js](file://lib/index.js#L578-L580)

### 双参数调用（键名+值）：设置单个值
传入键名和值，将指定数据项设置为新值。此操作会返回处理器实例本身，支持链式调用。

```js
processor.data('indentSize', 2)
```

**Section sources**
- [lib/index.js](file://lib/index.js#L572-L576)

### 单对象参数：整体替换数据
传入一个对象，用该对象完全替换现有的数据存储。

```js
processor.data({ htmlVoidElements: ['custom-element'] })
```

**Section sources**
- [lib/index.js](file://lib/index.js#L582-L585)

## 内部机制
`data()` 方法的数据存储基于 `this.namespace` 对象实现，该对象在 `Processor` 构造函数中初始化为空对象。

```mermaid
classDiagram
class Processor {
-attachers : PluginTuple[]
-compiler : Compiler
-frozen : boolean
-namespace : Data
-parser : Parser
-transformers : Pipeline
}
class Data {
+settings? : Settings
}
Processor --> Data : "namespace"
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L371-L450)

**Section sources**
- [lib/index.js](file://lib/index.js#L436-L439)

## 冻结状态限制
`data()` 方法的修改操作受到处理器冻结状态的严格限制。一旦处理器被冻结，任何尝试修改数据的行为都将抛出错误。

```mermaid
sequenceDiagram
participant Processor
participant DataMethod
participant AssertUnfrozen
Processor->>DataMethod : data('key', 'value')
DataMethod->>AssertUnfrozen : assertUnfrozen('data', frozen)
alt 处理器已冻结
AssertUnfrozen-->>DataMethod : 抛出错误
DataMethod-->>Processor : "Cannot call `data` on a frozen processor"
else 处理器未冻结
AssertUnfrozen-->>DataMethod : 通过验证
DataMethod-->>Processor : 执行数据设置
end
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L572-L576)
- [lib/index.js](file://lib/index.js#L1231-L1239)

**Section sources**
- [test/freeze.js](file://test/freeze.js#L50-L65)

## 跨插件数据共享示例
以下示例展示了如何通过 `data()` 方法在多个插件间共享 HTML 自闭合标签列表：

```js
const processor = unified()
  // 设置共享数据
  .data('htmlVoidElements', ['area', 'base', 'br', 'col', 'embed', 'hr', 'img'])

// 插件A：读取自闭合标签列表
function pluginA() {
  const voidElements = this.data('htmlVoidElements')
  // 使用 voidElements 进行处理...
}

// 插件B：同样读取同一份数据
function pluginB() {
  const voidElements = this.data('htmlVoidElements')
  // 基于相同配置进行处理...
}

processor.use(pluginA).use(pluginB)
```

这种模式确保了所有相关插件都基于一致的配置运行，提高了系统的可靠性和可维护性。

**Section sources**
- [test/data.js](file://test/data.js#L10-L55)

## TypeScript 类型扩展
通过声明合并（Declaration Merging）机制，可以在 TypeScript 中安全地扩展 `Data` 接口以支持自定义数据类型。

```mermaid
flowchart TD
Start["开始"] --> Declare["声明模块 unified"]
Declare --> Interface["定义 Data 接口扩展"]
Interface --> Property["添加自定义属性"]
Property --> Example["示例：htmlVoidElements?: string[]"]
Example --> Merge["类型系统自动合并"]
Merge --> Safe["实现类型安全访问"]
Safe --> End["完成"]
```

**Diagram sources **
- [index.d.ts](file://index.d.ts#L75-L77)

**Section sources**
- [index.d.ts](file://index.d.ts#L60-L77)

## 结论
`data()` 方法是 unified 架构中实现插件间通信和配置共享的关键组件。它通过简单的 API 设计提供了强大的数据管理能力，同时通过冻结机制保证了处理流程的稳定性。结合 TypeScript 的声明合并特性，还能实现完整的类型安全保障，是构建可扩展文本处理系统的重要基础。