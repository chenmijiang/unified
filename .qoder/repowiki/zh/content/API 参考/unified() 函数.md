# unified() 函数

<cite>
**本文档中引用的文件**  
- [lib/index.js](file://lib/index.js)
- [lib/callable-instance.js](file://lib/callable-instance.js)
- [index.js](file://index.js)
- [index.d.ts](file://index.d.ts)
</cite>

## 目录
1. [简介](#简介)
2. [函数签名与返回类型](#函数签名与返回类型)
3. [处理器工厂函数的角色](#处理器工厂函数的角色)
4. [JavaScript 与 TypeScript 环境下的行为差异](#javascript-与-typescript-环境下的行为差异)
5. [可调用实例的实现机制](#可调用实例的实现机制)
6. [基本使用示例](#基本使用示例)
7. [插件生态系统中的核心地位](#插件生态系统中的核心地位)

## 简介
`unified()` 函数是 unified 处理框架的核心入口点，用于创建可配置的 `Processor` 实例。该函数本质上是一个单例冻结的 `Processor` 对象，通过调用它可生成新的未冻结处理器实例，从而支持链式配置和插件扩展。`unified` 提供了统一的接口来处理语法树（syntax tree）的解析、转换和序列化流程。

**Section sources**
- [lib/index.js](file://lib/index.js#L1196)

## 函数签名与返回类型
`unified()` 函数本身是一个导出的常量，其值为一个已冻结的 `Processor` 实例。当直接调用 `unified()` 时，会返回一个新的、未冻结的 `Processor` 实例，允许进行进一步配置。

函数签名如下：
```ts
export const unified: Processor
```

调用 `unified()` 的返回类型为 `Processor<ParseTree, HeadTree, TailTree, CompileTree, CompileResult>`，表示一个泛型化的处理器对象，能够处理从解析到编译的完整流程。

**Section sources**
- [lib/index.js](file://lib/index.js#L1196)
- [index.d.ts](file://index.d.ts#L1-L106)

## 处理器工厂函数的角色
`unified()` 作为处理器工厂函数，其主要职责是初始化并返回一个可配置的 `Processor` 实例。每次调用 `unified()` 都会基于原始冻结实例调用 `copy()` 方法，生成一个全新的、独立的处理器实例，确保配置变更不会影响全局状态。

该工厂模式支持以下核心操作：
- 插件注册（`.use()`）
- 数据配置（`.data()`）
- 文本解析（`.parse()`）
- 语法树运行（`.run()`）
- 内容序列化（`.stringify()`）
- 同步/异步处理（`.process()` / `.processSync()`）

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)

## JavaScript 与 TypeScript 环境下的行为差异
在 **JavaScript** 环境中，`unified()` 表现为一个普通的对象，但通过 `CallableInstance` 实现了“可调用对象”的特性，即可以像函数一样被调用（`unified()`），同时具备对象的方法（如 `.use()`、`.process()`）。

在 **TypeScript** 环境中，`unified` 的类型定义通过泛型参数精确描述了处理器在不同阶段输入输出的节点类型和编译结果。用户可以通过扩展 `Data`、`Settings` 和 `CompileResultMap` 接口来自定义数据结构、配置选项和编译结果类型，从而获得更强的类型安全。

例如，可通过模块增强（module augmentation）注册自定义编译结果：
```ts
declare module 'unified' {
  interface CompileResultMap {
    ReactNode: ReactNode
  }
}
```

**Section sources**
- [index.d.ts](file://index.d.ts#L1-L106)
- [lib/index.js](file://lib/index.js#L371-L1166)

## 可调用实例的实现机制
`unified()` 的可调用性来源于 `CallableInstance` 类的实现，该类位于 `lib/callable-instance.js`。其核心原理是利用 JavaScript 的原型继承和函数对象特性，将一个普通类的实例方法包装成可调用的函数。

具体实现方式如下：
1. `Processor` 类继承自 `CallableInstance`。
2. 构造函数中调用 `super('copy')`，指定当对象被调用时执行 `copy` 方法。
3. `CallableInstance` 将 `copy` 方法绑定到函数对象上，并设置其原型链，使其表现如同一个函数。

这样，`unified` 实例既可以作为函数调用（生成新处理器），又可以访问 `Processor` 上的所有方法。

```mermaid
classDiagram
class CallableInstance {
+constructor(property : string | symbol)
+apply(...args) : unknown
}
class Processor {
+copy()
+use()
+data()
+parse()
+run()
+stringify()
+process()
}
Processor --|> CallableInstance : 继承
```

**Diagram sources**
- [lib/callable-instance.js](file://lib/callable-instance.js#L0-L44)
- [lib/index.js](file://lib/index.js#L371-L1166)

## 基本使用示例
以下为 `unified()` 的典型使用方式：

### 创建处理器并链式调用
```js
import {unified} from 'unified'

const processor = unified()
  .use(pluginA, {option: true})
  .use(pluginB)
  .data('key', 'value')
```

### 处理文本内容
```js
const file = await processor
  .use(parserPlugin)
  .use(transformerPlugin)
  .use(compilerPlugin)
  .process('输入文本')
```

### 同步处理
```js
const file = processor.processSync('输入文本')
console.log(String(file))
```

上述示例展示了如何通过 `unified()` 创建处理器，并通过 `.use()` 方法链式添加插件，最终完成文本的解析、转换和编译。

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)

## 插件生态系统中的核心地位
`unified()` 是整个插件生态系统的基础。所有插件（如 remark、rehype、retext）均基于此处理器模型构建。通过 `.use()` 方法，`unified` 支持多种插件形式：
- 单个插件函数
- 插件元组（带参数）
- 插件列表
- 预设（preset）配置

这种设计使得不同领域的语法处理器可以共享统一的接口和生命周期，极大提升了可组合性和可维护性。`unified` 不仅是一个工具函数，更是连接解析器、转换器和编译器的中枢，构成了一个高度模块化的文本处理架构。

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)