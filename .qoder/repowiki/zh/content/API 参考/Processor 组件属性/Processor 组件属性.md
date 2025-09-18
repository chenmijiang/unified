# Processor 组件属性

<cite>
**本文档中引用的文件**   
- [lib/index.js](file://lib/index.js)
- [test/process-compilers.js](file://test/process-compilers.js)
- [test/use.js](file://test/use.js)
</cite>

## 目录
1. [简介](#简介)
2. [核心属性：parser 与 compiler](#核心属性parser-与-compiler)
3. [内部工作机制](#内部工作机制)
4. [使用方法](#使用方法)
5. [使用示例](#使用示例)
6. [在处理管道中的关键作用](#在处理管道中的关键作用)

## 简介
`Processor` 是 unified 框架中的核心组件，用于构建内容处理管道。它通过 `parser` 和 `compiler` 属性分别定义了解析器和编译器，从而实现从原始文本到语法树的解析，以及从语法树到目标格式的序列化。本文档详细说明这两个属性的作用、设置方式及其在处理流程中的重要性。

## 核心属性：parser 与 compiler
`Processor` 类中定义了两个关键属性：`parser` 和 `compiler`，它们分别代表了解析器和编译器的实例或构造函数。

- **parser**：负责将输入的文本内容解析为统一的语法树（`Node`）。该属性的类型为 `Parser<Tree>`，其中 `Tree` 是解析后生成的节点类型。
- **compiler**：负责将语法树序列化为目标格式（如字符串或二进制数据）。该属性的类型为 `Compiler<Tree, Result>`，其中 `Tree` 是输入的节点类型，`Result` 是编译后的结果类型。

此外，还存在两个已弃用的属性 `Parser` 和 `Compiler`，建议使用小写的 `parser` 和 `compiler`。

**Section sources**
- [lib/index.js](file://lib/index.js#L367-L379)
- [lib/index.js](file://lib/index.js#L459-L467)

## 内部工作机制
`Processor` 的 `parser` 和 `compiler` 属性在处理流程的不同阶段被调用：

1. **parse 阶段**：当调用 `parse()` 方法时，`Processor` 会检查 `parser` 或 `Parser` 是否已设置。如果未设置，则抛出错误。随后，使用当前的 `parser` 将输入的文本转换为语法树。
2. **stringify 阶段**：当调用 `stringify()` 方法时，`Processor` 会检查 `compiler` 或 `Compiler` 是否已设置。如果未设置，则抛出错误。随后，使用当前的 `compiler` 将语法树转换为目标格式。

这些逻辑在 `lib/index.js` 中的 `parse()` 和 `stringify()` 方法中实现，并通过 `assertParser` 和 `assertCompiler` 函数确保必要的组件已配置。

**Section sources**
- [lib/index.js](file://lib/index.js#L645-L662)
- [lib/index.js](file://lib/index.js#L959-L996)

## 使用方法
可以通过以下两种方式设置 `parser` 和 `compiler`：

1. **直接赋值**：直接将解析器或编译器函数赋值给 `parser` 或 `compiler` 属性。
2. **使用 `use()` 方法**：通过插件系统使用 `use()` 方法来配置 `parser` 或 `compiler`。插件可以通过修改 `Processor` 实例的 `parser` 或 `compiler` 属性来注册自定义的解析器或编译器。

需要注意的是，一旦 `Processor` 被冻结（例如调用 `freeze()` 或执行处理操作），就不能再更改其配置。因此，在冻结之前必须完成所有配置。

**Section sources**
- [lib/index.js](file://lib/index.js#L800-L850)
- [test/use.js](file://test/use.js#L100-L150)

## 使用示例
以下是一些常见的使用示例：

### 设置 remark-parser 作为 parser
```js
import { unified } from 'unified';
import { remarkParse } from 'remark-parse';

const processor = unified()
  .use(remarkParse);
```

### 设置 rehype-stringify 作为 compiler
```js
import { unified } from 'unified';
import { rehypeStringify } from 'rehype-stringify';

const processor = unified()
  .use(rehypeStringify);
```

### 直接赋值示例
```js
import { unified } from 'unified';
import { simpleParser } from './util/simple.js';

const processor = unified();
processor.parser = simpleParser;
processor.compiler = function (tree) {
  return String(tree);
};
```

**Section sources**
- [test/process-compilers.js](file://test/process-compilers.js#L10-L30)
- [test/use.js](file://test/use.js#L200-L250)

## 在处理管道中的关键作用
`parser` 和 `compiler` 在构建特定格式处理管道（如 Markdown 到 HTML）中起着至关重要的作用。通过组合不同的解析器和编译器，可以灵活地创建各种内容转换流程。例如：

- 使用 `remark-parse` 将 Markdown 文本解析为 AST。
- 使用 `remark-rehype` 将 Markdown AST 转换为 HTML AST。
- 使用 `rehype-stringify` 将 HTML AST 序列化为 HTML 字符串。

这种模块化的设计使得 unified 框架具有高度的可扩展性和灵活性，能够适应多种内容处理需求。

**Section sources**
- [test/process-compilers.js](file://test/process-compilers.js#L10-L58)
- [lib/index.js](file://lib/index.js#L645-L662)
- [lib/index.js](file://lib/index.js#L959-L996)