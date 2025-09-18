# run() 与 runSync() 方法

<cite>
**本文档中引用的文件**  
- [lib/index.js](file://lib/index.js)
- [test/run.js](file://test/run.js)
- [test/run-sync.js](file://test/run-sync.js)
</cite>

## 目录
1. [简介](#简介)
2. [核心机制分析](#核心机制分析)
3. [run() 方法详解](#run-方法详解)
4. [runSync() 方法详解](#runsync-方法详解)
5. [异步与同步执行对比](#异步与同步执行对比)
6. [测试用例分析](#测试用例分析)
7. [处理器冻结机制](#处理器冻结机制)
8. [插件链执行中的核心地位](#插件链执行中的核心地位)

## 简介
`run()` 和 `runSync()` 是 unified 处理器中的核心方法，用于执行注册的 transformer 函数链。这两个方法在语法树处理流程中扮演着关键角色，分别支持异步和同步执行模式。`run()` 方法基于 trough 流水线机制，能够处理异步操作和回调模式；而 `runSync()` 则为同步版本，适用于无需异步变换的场景。本文档将深入分析这两个方法的工作机制、差异以及在实际应用中的使用方式。

## 核心机制分析

```mermaid
flowchart TD
Start([开始]) --> Freeze["冻结处理器"]
Freeze --> CheckAsync["检查异步操作"]
CheckAsync --> |异步| RunAsync["执行 run()"]
CheckAsync --> |同步| RunSync["执行 runSync()"]
RunAsync --> Pipeline["通过 trough 流水线执行 transformers"]
RunSync --> Pipeline
Pipeline --> Transform["依次执行注册的 transformer 函数"]
Transform --> HandleError["处理错误和中间状态"]
HandleError --> Output["返回转换后的语法树"]
Output --> End([结束])
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L866-L918)
- [lib/index.js](file://lib/index.js#L937-L957)

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)

## run() 方法详解

`run()` 方法是 unified 处理器中用于执行 transformer 函数链的核心异步方法。它接收语法树（tree）和文件对象（file），并通过 trough 流水线依次执行所有注册的 transformer 函数。

该方法首先验证输入的语法树有效性，然后冻结处理器以确保配置的一致性。通过检查参数顺序，`run()` 支持灵活的调用方式：当第二个参数为函数时，会被识别为回调函数（done），而文件对象（file）则变为可选参数。

在执行机制上，`run()` 返回一个 Promise 或直接调用回调函数，实现了现代 JavaScript 中常见的异步编程模式。其内部使用 executor 函数来统一处理 Promise 和回调两种模式，通过 `transformers.run()` 调用 trough 流水线执行所有的 transformer 函数。

```mermaid
sequenceDiagram
participant User as "用户代码"
participant Run as "run() 方法"
participant Trough as "trough 流水线"
participant Transformer as "Transformer 函数"
User->>Run : 调用 run(tree, file, done)
Run->>Run : 验证语法树并冻结处理器
Run->>Run : 参数重排file 和 done
Run->>Run : 创建 executor 函数
Run->>Trough : 执行 transformers.run()
loop 每个注册的 transformer
Trough->>Transformer : 调用 transformer(tree, file, next)
alt 同步返回
Transformer-->>Trough : 直接返回结果或错误
else 异步操作
Transformer->>Transformer : 执行异步逻辑
Transformer-->>Trough : 调用 next(error, tree, file)
end
end
Trough->>Run : 返回最终结果
Run->>User : 通过 done 回调或 Promise 返回结果
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L866-L918)
- [test/run.js](file://test/run.js#L1-L585)

**Section sources**
- [lib/index.js](file://lib/index.js#L866-L918)

## runSync() 方法详解

`runSync()` 方法是 `run()` 的同步版本，专为不需要异步操作的场景设计。与 `run()` 不同，`runSync()` 在检测到异步操作时会抛出错误，确保执行过程完全同步。

该方法的核心实现是通过调用 `run()` 方法并使用特殊的回调函数来捕获结果。它维护了两个内部状态变量：`complete` 用于标记执行是否完成，`result` 用于存储最终结果。通过 `assertDone()` 断言函数，`runSync()` 能够检测到异步完成的情况并抛出相应的错误提示。

`runSync()` 的设计体现了对使用场景的明确区分：当开发者确定所有 transformer 都是同步操作时，可以使用此方法获得更简单的调用模式和更好的性能表现。然而，一旦存在任何异步操作，该方法就会失败并提示用户改用 `run()` 方法。

```mermaid
flowchart TD
Start([runSync 开始]) --> Validate["验证语法树"]
Validate --> Freeze["冻结处理器"]
Freeze --> CallRun["调用 this.run()"]
CallRun --> SetupCallback["设置 realDone 回调"]
SetupCallback --> Execute["执行流水线"]
Execute --> CheckComplete["检查 complete 标志"]
CheckComplete --> |未完成| ThrowError["抛出异步错误"]
CheckComplete --> |已完成| ReturnResult["返回 result"]
ReturnResult --> End([runSync 结束])
subgraph realDone Callback
CallbackStart([realDone 调用]) --> HandleError["调用 bail(error)"]
HandleError --> StoreResult["存储 result = tree"]
StoreResult --> SetComplete["设置 complete = true"]
SetComplete --> CallbackEnd([回调结束])
end
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L937-L957)
- [test/run-sync.js](file://test/run-sync.js#L1-L182)

**Section sources**
- [lib/index.js](file://lib/index.js#L937-L957)

## 异步与同步执行对比

| 特性 | run() | runSync() |
|------|------|----------|
| **执行模式** | 异步 | 同步 |
| **返回值** | Promise 或通过回调返回 | 直接返回结果 |
| **错误处理** | 通过 Promise reject 或回调 error 参数 | 抛出异常或通过 bail() 处理 |
| **性能开销** | 包含事件循环开销 | 无额外开销 |
| **调用堆栈** | 可能被中断，支持异步堆栈 | 连续执行，完整同步堆栈 |
| **适用场景** | 包含异步操作的 transformer 链 | 纯同步 transformer 链 |
| **异常行为** | 正常处理异步操作 | 检测到异步操作时抛出错误 |

**Section sources**
- [lib/index.js](file://lib/index.js#L866-L957)

## 测试用例分析

通过对 `test/run.js` 和 `test/run-sync.js` 中的测试案例分析，我们可以深入了解这两个方法的实际使用方式和边界情况。

在 `test/run.js` 中，测试覆盖了各种异步场景，包括：
- 同步 transformer 返回错误
- 同步 transformer 返回新语法树
- 通过 next 回调传递错误（同步和异步）
- Promise 被拒绝或解析的情况
- async 函数的支持

这些测试验证了 `run()` 方法对各种异步模式的完整支持，展示了如何正确传递 tree 和 file 参数，以及如何处理中间状态和捕获异常。

相比之下，`test/run-sync.js` 的测试重点在于验证同步行为和错误检测：
- 验证缺少 tree 参数时的错误抛出
- 测试同步 transformer 的正常执行
- 检测异步操作并抛出特定错误
- 验证 uncaughtException 和 unhandledRejection 事件的触发

这些测试案例共同展示了两个方法在实际应用中的行为差异和使用注意事项。

**Section sources**
- [test/run.js](file://test/run.js#L1-L585)
- [test/run-sync.js](file://test/run-sync.js#L1-L182)

## 处理器冻结机制

`run()` 和 `runSync()` 方法都依赖于处理器的冻结机制。当调用这些方法时，处理器会自动冻结，确保在执行过程中配置不会发生变化。这一机制通过 `freeze()` 方法实现，它会遍历所有已注册的插件（attachers），调用它们的 attacher 函数来获取 transformer，并将其添加到内部的 `transformers` 流水线中。

冻结过程的关键在于 `freezeIndex` 和 `frozen` 状态变量的管理。`freezeIndex` 跟踪当前正在处理的插件索引，而 `frozen` 标志位确保处理器只能被冻结一次。这种设计保证了处理器配置的一致性和可预测性，防止在执行过程中发生意外的配置变更。

**Section sources**
- [lib/index.js](file://lib/index.js#L508-L557)

## 插件链执行中的核心地位

`run()` 和 `runSync()` 方法在 unified 的插件链执行中处于核心地位。它们连接了 parse 阶段和 stringify 阶段，构成了整个处理流程的"运行"阶段。通过 `trough` 流水线，这些方法能够有序地执行所有注册的 transformer 函数，实现从原始语法树到最终输出的逐步转换。

在实际的处理流程中，`process()` 和 `processSync()` 方法都会调用 `run()` 或 `runSync()` 来完成核心的转换工作。这种分层设计使得 unified 具有高度的模块化和灵活性，允许开发者根据需要选择合适的执行模式。

**Section sources**
- [lib/index.js](file://lib/index.js#L645-L706)
- [lib/index.js](file://lib/index.js#L708-L780)