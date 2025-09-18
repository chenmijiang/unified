# compiler 属性

<cite>
**本文档中引用的文件**   
- [lib/index.js](file://lib/index.js)
- [test/stringify.js](file://test/stringify.js)
- [test/process-compilers.js](file://test/process-compilers.js)
</cite>

## 目录
1. [简介](#简介)
2. [compiler 属性详解](#compiler-属性详解)
3. [插件注册与自定义编译器](#插件注册与自定义编译器)
4. [stringify 与 process 方法中的调用机制](#stringify-与-process-方法中的调用机制)
5. [实际应用示例](#实际应用示例)
6. [结果处理：file.value 与 file.result](#结果处理filevalue-与-fileresult)
7. [旧版 Compiler 属性的废弃说明](#旧版-compiler-属性的废弃说明)

## 简介
`compiler` 属性是 Unified 处理器中的核心组成部分，负责在处理流程的最后阶段将变换后的抽象语法树（AST）序列化为最终输出。该属性通常返回字符串或 `Uint8Array`，但也可能返回其他类型的结果（如 React 树）。本文档详细说明 `compiler` 的作用、配置方式及其在 `stringify()` 和 `process()` 方法中的调用时机。

**Section sources**
- [lib/index.js](file://lib/index.js#L21-L35)

## compiler 属性详解
`compiler` 是一个函数类型的属性，定义为 `Compiler<Tree, Result>`，接收两个参数：
- `tree`：待编译的语法树节点（`Node` 类型）
- `file`：与该树关联的 `VFile` 实例

其返回值为编译结果，通常是 `string` 或 `Uint8Array`，用于写入 `file.value`；若返回非文本值，则写入 `file.result`。

该属性在处理器中通过 `this.compiler` 访问，并在调用 `stringify`、`process` 等方法时被激活。

```mermaid
flowchart TD
Start([开始编译]) --> CheckCompiler["检查 compiler 是否存在"]
CheckCompiler --> |存在| CallCompiler["调用 compiler(tree, file)"]
CallCompiler --> IsStringValue{"返回值是否为 string 或 Uint8Array?"}
IsStringValue --> |是| WriteToValue["写入 file.value"]
IsStringValue --> |否| WriteToResult["写入 file.result"]
WriteToValue --> End([编译完成])
WriteToResult --> End
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L959-L996)
- [test/stringify.js](file://test/stringify.js#L20-L44)

**Section sources**
- [lib/index.js](file://lib/index.js#L420-L430)

## 插件注册与自定义编译器
可以通过 `use()` 方法注册一个设置 `compiler` 的插件，或直接赋值给 `processor.compiler` 来自定义序列化行为。

### 使用 use() 方法注册插件
插件可通过返回一个配置了 `compiler` 的函数来设置编译器：

```js
processor.use(function () {
  this.compiler = function (tree, file) {
    return 'custom output';
  };
});
```

### 直接赋值
也可以直接为 `compiler` 属性赋值：

```js
processor.compiler = function (tree, file) {
  return 'direct assignment output';
};
```

这种方式适用于快速原型开发或简单场景。

**Section sources**
- [lib/index.js](file://lib/index.js#L1085-L1165)

## stringify 与 process 方法中的调用机制
### stringify 方法
`stringify(tree, file)` 方法专门用于执行编译阶段。它会冻结处理器，获取当前的 `compiler`（优先使用 `this.compiler`，否则回退到 `this.Compiler`），并调用该函数进行编译。

```js
stringify(tree, file) {
  this.freeze();
  const realFile = vfile(file);
  const compiler = this.compiler || this.Compiler;
  assertCompiler('stringify', compiler);
  return compiler(tree, realFile);
}
```

### process 方法
`process(file, done)` 方法完整执行解析、运行和序列化三个阶段。在内部，它会依次调用 `parse`、`run` 和 `stringify`。当 `stringify` 返回结果后，根据结果类型决定写入 `file.value` 还是 `file.result`。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Processor as "Processor"
participant Compiler as "compiler"
Client->>Processor : process(file)
Processor->>Processor : parse(file)
Processor->>Processor : run(tree, file)
Processor->>Processor : stringify(tree, file)
Processor->>Compiler : compiler(tree, file)
Compiler-->>Processor : 返回结果
Processor->>Processor : 判断结果类型
alt 结果为 string 或 Uint8Array
Processor->>Processor : 写入 file.value
else 其他类型
Processor->>Processor : 写入 file.result
end
Processor-->>Client : 返回 file
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L650-L750)
- [lib/index.js](file://lib/index.js#L950-L1000)

**Section sources**
- [lib/index.js](file://lib/index.js#L650-L850)

## 实际应用示例
以 `rehype-stringify` 插件为例，其将 HTML AST 序列化为 HTML 字符串：

```js
import {unified} from 'unified';
import rehypeParse from 'rehype-parse';
import rehypeStringify from 'rehype-stringify';

const processor = unified()
  .use(rehypeParse)
  .use(rehypeStringify);

const file = await processor.process('<h1>Hello</h1>');
console.log(String(file)); // 输出: <h1>Hello</h1>
```

在此例中，`rehypeStringify` 插件设置了 `compiler` 函数，将 `hast` 树转换为 HTML 字符串。

**Section sources**
- [index.test-d.ts](file://index.test-d.ts#L423-L457)

## 结果处理：file.value 与 file.result
编译器的返回值根据其类型被写入不同的字段：
- 若返回 `string` 或 `Uint8Array`，则写入 `file.value`
- 否则写入 `file.result`

这一机制支持统一的文件模型，同时允许非序列化输出（如虚拟 DOM）的存在。

```js
if (looksLikeAValue(compileResult)) {
  file.value = compileResult;
} else {
  file.result = compileResult;
}
```

**Section sources**
- [lib/index.js](file://lib/index.js#L720-L730)
- [test/process-compilers.js](file://test/process-compilers.js#L10-L60)

## 旧版 Compiler 属性的废弃说明
历史上，Unified 使用大写的 `Compiler` 属性来设置编译器。但从现代版本起，该属性已被标记为 **deprecated**，推荐使用小写的 `compiler`。

尽管为了向后兼容仍保留 `this.Compiler` 作为回退选项（`const compiler = this.compiler || this.Compiler`），但新代码应始终使用 `compiler`。

> **注意**：未来主要版本中将移除对 `Compiler` 的支持，请尽快迁移。

**Section sources**
- [lib/index.js](file://lib/index.js#L380-L395)