# parse() 方法

<cite>
**本文档中引用的文件**   
- [lib/index.js](file://lib/index.js)
- [test/parse.js](file://test/parse.js)
- [test/freeze.js](file://test/freeze.js)
</cite>

## 目录
1. [简介](#简介)
2. [核心实现机制](#核心实现机制)
3. [输入处理与类型转换](#输入处理与类型转换)
4. [解析器依赖与验证](#解析器依赖与验证)
5. [冻结机制集成](#冻结机制集成)
6. [测试用例分析](#测试用例分析)
7. [同步使用示例](#同步使用示例)
8. [错误边界处理](#错误边界处理)
9. [与其他处理阶段的关系](#与其他处理阶段的关系)

## 简介
`parse()` 方法是 unified 处理管道中的核心解析入口，负责将输入内容（字符串或 VFile 对象）转换为抽象语法树（AST）。该方法仅执行解析阶段，不参与后续的变换或序列化操作。在调用时会自动触发处理器的冻结机制，确保配置的一致性。

**Section sources**
- [lib/index.js](file://lib/index.js#L621-L662)

## 核心实现机制
`parse()` 方法通过调用配置的解析器组件将输入内容转换为 AST 结构。其核心逻辑包括冻结处理器、标准化输入文件、获取解析器实例并执行解析过程。返回值为符合 Node 类型的树结构。

```mermaid
flowchart TD
Start([parse() 调用]) --> Freeze["触发 freeze()"]
Freeze --> Normalize["标准化输入为 VFile"]
Normalize --> GetParser["获取 parser 实例"]
GetParser --> Validate["验证解析器存在"]
Validate --> Execute["执行解析器函数"]
Execute --> Return["返回 AST 树结构"]
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L621-L662)

**Section sources**
- [lib/index.js](file://lib/index.js#L621-L662)

## 输入处理与类型转换
方法接受兼容 VFile 构造函数的任意输入，包括字符串或 VFile 实例。内部通过 `vfile()` 辅助函数进行标准化处理，确保输入统一为 VFile 对象格式，然后将其内容转换为字符串传递给解析器。

**Section sources**
- [lib/index.js](file://lib/index.js#L621-L662)
- [lib/index.js](file://lib/index.js#L1272-L1280)

## 解析器依赖与验证
`parse()` 方法依赖于处理器上配置的 `parser` 组件。在执行解析前会通过 `assertParser()` 函数验证解析器的存在性和有效性。如果未配置解析器，将抛出 "Cannot `parse` without `parser`" 错误。

```mermaid
flowchart TD
CheckParser["检查 parser 属性"] --> HasParser{存在?}
HasParser --> |是| UseParser["使用 parser"]
HasParser --> |否| CheckParserLegacy["检查 Parser 属性"]
CheckParserLegacy --> HasLegacy{存在?}
HasLegacy --> |是| UseLegacy["使用 Parser (已弃用)"]
HasLegacy --> |否| ThrowError["抛出 TypeError"]
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L621-L662)
- [lib/index.js](file://lib/index.js#L1300-L1307)

**Section sources**
- [lib/index.js](file://lib/index.js#L621-L662)

## 冻结机制集成
在解析执行前，`parse()` 会自动调用 `freeze()` 方法冻结处理器。这一机制确保了处理器配置的不可变性，防止在解析过程中被意外修改。冻结操作是幂等的，已冻结的处理器再次调用不会产生额外影响。

**Section sources**
- [lib/index.js](file://lib/index.js#L621-L662)
- [test/freeze.js](file://test/freeze.js#L60-L120)

## 测试用例分析
测试文件 `test/parse.js` 验证了 `parse()` 方法的核心行为，包括：无解析器时抛出错误、支持普通函数解析器、支持箭头函数解析器等场景。这些测试确保了方法对不同类型解析器实现的兼容性。

```mermaid
flowchart TD
TestCase["测试用例"] --> NoParser["无解析器测试"]
TestCase --> PlainFunction["普通函数解析器"]
TestCase --> ArrowFunction["箭头函数解析器"]
NoParser --> ExpectThrow["期望抛出错误"]
PlainFunction --> ValidateArgs["验证参数类型"]
PlainFunction --> ReturnNode["返回预期节点"]
ArrowFunction --> ValidateArgs
ArrowFunction --> ReturnNode
```

**Diagram sources**
- [test/parse.js](file://test/parse.js#L0-L39)

**Section sources**
- [test/parse.js](file://test/parse.js#L0-L39)

## 同步使用示例
```js
const processor = unified()
processor.parser = function (document, file) {
  return {type: 'root', children: []}
}
const tree = processor.parse('Hello world')
```
上述代码展示了 `parse()` 的典型同步使用方式，通过直接设置 `parser` 属性并调用 `parse()` 方法实现内容解析。

**Section sources**
- [test/parse.js](file://test/parse.js#L0-L39)

## 错误边界处理
当缺少必要的解析器配置时，`parse()` 方法会抛出明确的 `TypeError` 异常，提示 "Cannot `parse` without `parser`"。这种设计提供了清晰的错误反馈，帮助开发者快速定位配置问题。

**Section sources**
- [lib/index.js](file://lib/index.js#L1300-L1307)
- [test/parse.js](file://test/parse.js#L0-L39)

## 与其他处理阶段的关系
`parse()` 仅负责解析阶段，是完整处理流程的第一步。它不参与后续的 `run`（变换）和 `stringify`（序列化）阶段。在异步处理流程中，`parse()` 作为前置步骤为后续操作提供初始 AST 结构。

**Section sources**
- [lib/index.js](file://lib/index.js#L621-L662)
- [lib/index.js](file://lib/index.js#L664-L718)