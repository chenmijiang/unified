# Processor 处理流程 API

<cite>
**本文档中引用的文件**  
- [lib/index.js](file://lib/index.js)
- [test/parse.js](file://test/parse.js)
- [test/run.js](file://test/run.js)
- [test/stringify.js](file://test/stringify.js)
- [test/process.js](file://test/process.js)
- [test/process-sync.js](file://test/process-sync.js)
- [test/run-sync.js](file://test/run-sync.js)
- [test/freeze.js](file://test/freeze.js)
- [test/util/simple.js](file://test/util/simple.js)
</cite>

## 目录
1. [简介](#简介)
2. [核心处理流程方法](#核心处理流程方法)
3. [同步与异步方法对比](#同步与异步方法对比)
4. [冻结处理器的调用限制](#冻结处理器的调用限制)
5. [测试用例参考](#测试用例参考)
6. [处理流水线流程图](#处理流水线流程图)

## 简介
`Processor` 是 unified 框架中的核心类，用于定义和执行统一的处理流水线。该处理器支持四个主要阶段：解析（parse）、运行（run）、序列化（stringify）和完整处理（process）。每个阶段由特定的方法实现，共同构成一个完整的文本或语法树处理流程。本文档详细说明 `parse()`、`run()`/`runSync()`、`stringify()` 和 `process()`/`processSync()` 方法的角色、行为、调用方式及在冻结处理器上的限制。

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)

## 核心处理流程方法

### parse()
`parse()` 方法负责将输入内容（如字符串或文件）转换为语法树（AST）。该方法依赖于已配置的 `parser` 函数，若未设置则抛出错误。调用 `parse()` 会自动冻结处理器，确保后续配置不会影响当前处理流程。

此方法仅执行解析阶段，不涉及变换或编译。返回值为解析生成的语法树节点。

**Section sources**
- [lib/index.js](file://lib/index.js#L780-L795)
- [test/parse.js](file://test/parse.js#L0-L40)

### run() / runSync()
`run()` 方法执行处理器中注册的所有变换器（transformers），对给定的语法树进行处理。它接受一个语法树和可选的文件对象，并可通过回调函数或 Promise 获取结果。`run()` 支持异步变换器，适用于包含异步逻辑的插件。

`runSync()` 是 `run()` 的同步版本，要求所有变换器均为同步函数。若存在异步变换器，将抛出错误并提示使用 `run()`。

**Section sources**
- [lib/index.js](file://lib/index.js#L850-L950)
- [test/run.js](file://test/run.js#L0-L585)
- [test/run-sync.js](file://test/run-sync.js#L0-L182)

### stringify()
`stringify()` 方法将处理后的语法树编译为最终输出，通常是字符串或二进制数据。该方法依赖于已配置的 `compiler` 函数，若未设置则抛出错误。与 `parse()` 类似，调用 `stringify()` 也会冻结处理器。

该方法仅执行编译阶段，不参与解析或变换。

**Section sources**
- [lib/index.js](file://lib/index.js#L1080-L1105)
- [test/stringify.js](file://test/stringify.js#L0-L45)

### process() / processSync()
`process()` 执行完整的处理流水线：先调用 `parse()` 将输入转为语法树，再通过 `run()` 应用所有变换器，最后使用 `stringify()` 编译结果。该方法支持异步操作，可通过回调或 Promise 获取最终文件对象。

`processSync()` 是其同步版本，要求所有变换器均为同步函数。若存在异步变换器，将抛出运行时错误。

**Section sources**
- [lib/index.js](file://lib/index.js#L800-L845)
- [test/process.js](file://test/process.js#L0-L96)
- [test/process-sync.js](file://test/process-sync.js#L0-L81)

## 同步与异步方法对比

| 特性 | `run()` / `process()` | `runSync()` / `processSync()` |
|------|------------------------|-------------------------------|
| **调用方式** | 支持回调函数或返回 Promise | 直接返回结果或抛出异常 |
| **异步支持** | 支持异步变换器 | 仅支持同步变换器 |
| **错误处理** | 通过回调或 Promise 捕获错误 | 同步抛出错误 |
| **性能影响** | 异步开销，适合复杂或 I/O 操作 | 更快执行，适合简单同步逻辑 |
| **使用场景** | 需要异步插件（如网络请求、文件读取） | 纯同步变换，追求性能 |

**Section sources**
- [lib/index.js](file://lib/index.js#L850-L950)
- [lib/index.js](file://lib/index.js#L1000-L1045)
- [test/run-sync.js](file://test/run-sync.js#L0-L182)
- [test/process-sync.js](file://test/process-sync.js#L0-L81)

## 冻结处理器的调用限制
处理器在首次调用 `parse()`、`run()`、`process()` 等方法时会自动冻结，也可通过显式调用 `freeze()` 冻结。冻结后，以下操作受限：
- 不可再调用 `use()` 添加插件
- 不可再调用 `data(key, value)` 修改数据
- 但可安全调用 `parse()`、`run()`、`stringify()`、`process()` 等处理方法

冻结处理器旨在确保处理流程的一致性和可预测性。若需修改配置，应调用处理器函数创建新的未冻结实例。

**Section sources**
- [lib/index.js](file://lib/index.js#L750-L775)
- [test/freeze.js](file://test/freeze.js#L0-L237)

## 测试用例参考
测试文件提供了各方法的实际调用示例：

- `test/parse.js` 展示如何设置 `parser` 并验证输入输出。
- `test/run.js` 演示同步与异步变换器的错误传递和结果返回。
- `test/stringify.js` 验证 `compiler` 的调用参数和返回值。
- `test/process.js` 和 `test/process-sync.js` 分别展示异步和同步完整流程的使用方式。
- `test/freeze.js` 验证冻结状态下各方法的可调用性。

这些测试用例证实了方法签名、错误处理机制以及冻结行为的正确性。

**Section sources**
- [test/parse.js](file://test/parse.js#L0-L40)
- [test/run.js](file://test/run.js#L0-L585)
- [test/stringify.js](file://test/stringify.js#L0-L45)
- [test/process.js](file://test/process.js#L0-L96)
- [test/process-sync.js](file://test/process-sync.js#L0-L81)
- [test/freeze.js](file://test/freeze.js#L0-L237)

## 处理流水线流程图

```mermaid
flowchart TD
Start([输入文本或文件]) --> Parse["parse()\n将输入转换为语法树"]
Parse --> Run["run()/runSync()\n执行变换器流水线"]
Run --> Stringify["stringify()\n将树编译为输出"]
Stringify --> End([最终输出])
Process["process()/processSync()\n执行完整流程"] --> Parse
Process --> Run
Process --> Stringify
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L780-L1105)

**Section sources**
- [lib/index.js](file://lib/index.js#L780-L1105)