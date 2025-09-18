# 语法树与unist

<cite>
**本文档中引用的文件**  
- [lib/index.js](file://lib/index.js)
- [test/parse.js](file://test/parse.js)
- [test/run.js](file://test/run.js)
- [test/stringify.js](file://test/stringify.js)
- [index.d.ts](file://index.d.ts)
</cite>

## 目录
1. [引言](#引言)
2. [unist规范与Node接口](#unist规范与node接口)
3. [unified框架中的处理流程](#unified框架中的处理流程)
4. [AST节点操作示例](#ast节点操作示例)
5. [TypeScript中的类型安全实现](#typescript中的类型安全实现)
6. [结论](#结论)

## 引言
`unified` 是一个用于处理语法树（Abstract Syntax Tree, AST）的通用框架，广泛应用于Markdown、HTML等文本格式的解析、转换和序列化。其核心依赖于 `unist` 规范，该规范定义了统一的树形结构表示方式。本文将深入阐述 `unist` 在 `unified` 框架中的核心作用，解析 `Node` 接口的结构及其在 `parse`、`transform`、`stringify` 流程中的流转机制，并结合源码说明语法树如何在各个阶段被创建、修改和处理。

## unist规范与Node接口

`unist`（Universal Syntax Tree）是一种通用的语法树规范，旨在为不同语言和格式的抽象语法树提供统一的数据结构标准。其核心是 `Node` 接口，所有语法树节点都必须遵循这一基本结构。

### Node接口的基本结构
根据 `unist` 规范，每个节点（Node）必须包含一个 `type` 字段，用于标识节点的类型。此外，节点可以包含其他任意属性，包括子节点列表（通常为 `children` 字段）或附加数据（如位置信息 `position`）。一个典型的 `Node` 结构如下：

```ts
interface Node {
  type: string
  [key: string]: unknown
}
```

在测试用例中可以观察到具体的节点实例，例如：
- `givenNode = {type: 'alpha'}` （来自 `test/parse.js`）
- `givenNode = {type: 'bravo'}` （来自 `test/run.js` 和 `test/stringify.js`）

这些简单的对象正是 `unist` 节点的体现，其中 `type` 字段是唯一强制要求的属性，用于区分不同类型的节点（如段落、强调、链接等）。

**Section sources**
- [test/parse.js](file://test/parse.js#L6)
- [test/run.js](file://test/run.js#L7)
- [test/stringify.js](file://test/stringify.js#L11)

## unified框架中的处理流程

`unified` 框架通过三个核心阶段处理文本：解析（parse）、变换（transform）和序列化（stringify）。整个流程围绕 `unist` 语法树展开，语法树在各阶段之间流转并被相应组件处理。

### 处理流程概述
1. **解析阶段（Parse）**：由 `parser` 将输入的文本字符串转换为符合 `unist` 规范的语法树。
2. **变换阶段（Transform）**：由一系列 `transformer` 对语法树进行修改、分析或验证。
3. **序列化阶段（Stringify）**：由 `compiler` 将最终的语法树转换回目标格式的文本或其他表示形式。

```mermaid
flowchart TD
A[输入文本] --> B[Parser]
B --> C[Unist语法树]
C --> D[Transformer 1]
D --> E[Transformer 2]
E --> F[...]
F --> G[Compiler]
G --> H[输出结果]
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L200-L250)
- [test/parse.js](file://test/parse.js#L10-L20)
- [test/run.js](file://test/run.js#L15-L30)
- [test/stringify.js](file://test/stringify.js#L20-L30)

### 解析阶段：语法树的创建
在解析阶段，`unified` 调用 `parse()` 方法，该方法依赖于已配置的 `parser`。`parser` 是一个函数，接收字符串和文件对象（`VFile`），并返回一个 `Node` 类型的语法树。

根据 `lib/index.js` 中的 `parse()` 方法实现：
- 方法首先调用 `this.freeze()` 冻结处理器，确保配置不再改变。
- 然后获取 `this.parser` 或 `this.Parser` 实例。
- 最后调用解析器函数，传入字符串化的文件内容，返回生成的语法树。

如果未配置 `parser`，`parse()` 会抛出错误，如 `test/parse.js` 中的测试所示：“Cannot `parse` without `parser`”。

**Section sources**
- [lib/index.js](file://lib/index.js#L200-L218)
- [test/parse.js](file://test/parse.js#L10-L25)

### 变换阶段：语法树的流转与修改
变换阶段由 `run()` 方法驱动。此阶段接收一个已存在的语法树（通常由 `parse()` 生成），并将其传递给一系列通过 `use()` 方法注册的 `transformer`。

`lib/index.js` 中的 `run()` 方法逻辑如下：
- 它接受一个 `tree`（语法树）、一个可选的 `file`（文件对象）和一个回调函数 `done`。
- 所有注册的 `transformer` 被组织在一个管道（`trough`）中，按顺序执行。
- 每个 `transformer` 可以同步或异步地修改 `tree` 和 `file`，并通过回调或返回值将结果传递给下一个处理器。

`test/run.js` 提供了丰富的测试用例，展示了 `transformer` 如何返回新节点、传递错误或通过 `next` 回调进行异步处理。例如，一个 `transformer` 可以将 `givenNode`（`{type: 'bravo'}`）替换为 `otherNode`（`{type: 'charlie'}`）。

**Section sources**
- [lib/index.js](file://lib/index.js#L250-L300)
- [test/run.js](file://test/run.js#L15-L100)

### 序列化阶段：语法树的编译
在序列化阶段，`stringify()` 方法被调用，它依赖于已配置的 `compiler`。`compiler` 接收最终的语法树和文件对象，并将其“编译”成目标格式。

`lib/index.js` 中的 `process()` 方法整合了整个流程，在 `run()` 完成后，它会调用 `stringify()`：
- 获取 `this.compiler` 实例。
- 调用编译器函数，传入变换后的语法树。
- 将编译结果（通常是字符串）赋值给 `file.value`。

如果未配置 `compiler`，`stringify()` 会抛出错误，如 `test/stringify.js` 中的测试所示：“Cannot `stringify` without `compiler`”。

**Section sources**
- [lib/index.js](file://lib/index.js#L300-L350)
- [test/stringify.js](file://test/stringify.js#L20-L30)

## AST节点操作示例

在 `transformer` 中，开发者可以对 `unist` 语法树进行各种操作。以下是一些常见的操作模式：

### 访问子节点
许多节点（如 `root` 或 `paragraph`）具有 `children` 属性，这是一个包含子节点的数组。可以通过遍历 `children` 来访问和处理它们。

```js
function transformer(tree) {
  // 访问根节点的所有子节点
  tree.children.forEach(child => {
    console.log(child.type); // 输出子节点的类型
  });
}
```

### 修改节点属性
可以直接修改节点的属性，例如更改 `type` 或添加自定义数据。

```js
function transformer(tree) {
  // 将所有 'emphasis' 节点改为 'strong'
  visit(tree, 'emphasis', (node) => {
    node.type = 'strong';
  });
}
```

### 添加或删除节点
可以通过操作 `children` 数组来添加或删除节点。

```js
function transformer(tree) {
  // 为每个段落添加一个注释节点
  visit(tree, 'paragraph', (node) => {
    node.children.push({ type: 'comment', value: 'This is a paragraph.' });
  });
}
```

**Section sources**
- [lib/index.js](file://lib/index.js#L250-L300)

## TypeScript中的类型安全实现

`unified` 框架利用 TypeScript 的泛型系统来确保类型安全，特别是在处理 `Parser`、`Transformer` 和 `Compiler` 时。

### 泛型在Processor中的应用
`Processor` 类使用多个泛型参数来精确描述其输入输出类型：
- `ParseTree`: `parse()` 方法返回的树的类型。
- `HeadTree`: `run()` 方法接收的树的类型。
- `TailTree`: `run()` 方法输出的树的类型。
- `CompileTree`: `stringify()` 方法接收的树的类型。
- `CompileResult`: `stringify()` 方法返回的结果类型。

这种设计确保了数据流的类型一致性。例如，如果 `Parser` 生成一个特定类型的树，`Transformer` 链必须能处理该类型，而 `Compiler` 必须能接受最终的树类型。

### 插件系统的类型约束
`Plugin` 类型使用条件类型来约束插件的行为：
- 如果插件输入是 `string`，则它应配置一个 `Parser`。
- 如果插件输出是 `CompileResults`，则它应配置一个 `Compiler`。
- 否则，它应返回一个 `Transformer`。

这保证了插件只能以正确的方式修改处理器，防止了类型错误。

**Section sources**
- [index.d.ts](file://index.d.ts#L1-L107)
- [lib/index.js](file://lib/index.js#L100-L150)

## 结论
`unist` 规范为 `unified` 框架提供了坚实的基础，其简单的 `Node` 接口（以 `type` 字段为核心）实现了跨语言和格式的语法树互操作性。`unified` 通过 `parse`、`transform` 和 `stringify` 三个阶段，清晰地划分了文本处理的职责。语法树在这些阶段中流转，由 `parser` 创建，被 `transformer` 修改，并最终由 `compiler` 序列化。结合 TypeScript 的强大类型系统，`unified` 不仅提供了灵活的处理能力，还确保了整个流程的类型安全，使得构建可靠、可维护的文本处理工具链成为可能。