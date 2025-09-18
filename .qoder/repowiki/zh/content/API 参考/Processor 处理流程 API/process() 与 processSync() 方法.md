<cite>
**Referenced Files in This Document**   
- [process.js](file://test/process.js)
- [process-sync.js](file://test/process-sync.js)
- [simple.js](file://test/util/simple.js)
- [index.js](file://lib/index.js)
</cite>

# process() 与 processSync() 方法

## Table of Contents
1. [简介](#简介)
2. [核心处理流程](#核心处理流程)
3. [异步处理：process()](#异步处理process)
4. [同步处理：processSync()](#同步处理processsync)
5. [处理器冻结机制](#处理器冻结机制)
6. [性能优化建议](#性能优化建议)
7. [错误处理与生命周期](#错误处理与生命周期)
8. [结论](#结论)

## 简介

`process()` 和 `processSync()` 是 unified 处理框架中的核心方法，用于执行从原始输入到最终输出的完整转换流程。这两个方法封装了 `parse` → `run` → `stringify` 三个阶段，实现了自动化处理管道。

`process()` 方法提供异步处理能力，支持 Promise 和回调函数两种调用方式；`processSync()` 则为同步版本，适用于确定性、无异步插件的场景。本文档将详细分析这两个方法的完整处理流程、生命周期、错误传播机制以及性能优化策略。

**Section sources**
- [process.js](file://test/process.js#L1-L96)
- [process-sync.js](file://test/process-sync.js#L1-L81)

## 核心处理流程

`process()` 和 `processSync()` 方法共同实现了统一的三阶段处理模型：

1. **解析阶段 (Parse)**：将原始输入（字符串或文件）解析为语法树（AST）
2. **运行阶段 (Run)**：通过一系列转换器（transformers）对语法树进行处理
3. **序列化阶段 (Stringify)**：将处理后的语法树编译为最终输出格式

```mermaid
flowchart TD
Start([输入: 字符串/VFile]) --> Parse["解析: parse()"]
Parse --> Run["转换: run()"]
Run --> Stringify["序列化: stringify()"]
Stringify --> End([输出: VFile])
style Parse fill:#4CAF50,stroke:#388E3C
style Run fill:#2196F3,stroke:#1976D2
style Stringify fill:#FF9800,stroke:#F57C00
```

**Diagram sources**
- [index.js](file://lib/index.js#L664-L807)
- [process.js](file://test/process.js#L1-L96)

## 异步处理：process()

`process()` 方法是统一处理流程的异步入口，支持两种调用模式：Promise 和回调函数。

### 调用方式

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Processor as "处理器"
participant Parser as "解析器"
participant Transformers as "转换器链"
participant Compiler as "编译器"
Client->>Processor : process(输入, 回调)
Processor->>Processor : freeze()
Processor->>Parser : parse(输入)
Parser-->>Processor : 语法树
Processor->>Transformers : run(语法树)
Transformers-->>Processor : 转换后的语法树
Processor->>Compiler : stringify(语法树)
Compiler-->>Processor : 编译结果
Processor->>Client : 调用回调(结果)
```

**Diagram sources**
- [index.js](file://lib/index.js#L664-L770)
- [process.js](file://test/process.js#L1-L96)

### 功能特性

- 支持 Promise 和回调函数两种异步模式
- 自动冻结处理器以确保配置一致性
- 完整的错误传播机制
- 返回包含处理结果的 VFile 对象

**Section sources**
- [index.js](file://lib/index.js#L664-L770)
- [process.js](file://test/process.js#L1-L96)

## 同步处理：processSync()

`processSync()` 方法提供同步处理能力，适用于无异步插件的确定性场景。

### 执行流程

```mermaid
flowchart TD
Input([输入]) --> Freeze["冻结处理器"]
Freeze --> Validate["验证解析器/编译器"]
Validate --> Parse["执行 parse()"]
Parse --> Run["执行 runSync()"]
Run --> Stringify["执行 stringify()"]
Stringify --> Output["返回 VFile"]
subgraph "关键检查"
Validate
end
style Freeze fill:#9C27B0,stroke:#7B1FA2
style Validate fill:#F44336,stroke:#D32F2F
```

**Diagram sources**
- [index.js](file://lib/index.js#L771-L807)
- [process-sync.js](file://test/process-sync.js#L1-L81)

### 限制与要求

- 禁止使用异步转换器
- 必须配置解析器和编译器
- 自动冻结处理器
- 直接返回处理结果

**Section sources**
- [index.js](file://lib/index.js#L771-L807)
- [process-sync.js](file://test/process-sync.js#L1-L81)

## 处理器冻结机制

处理器冻结是确保处理流程一致性和稳定性的关键机制。

### 冻结时机

以下操作会自动触发处理器冻结：
- `parse()`
- `run()`
- `runSync()`
- `stringify()`
- `process()`
- `processSync()`

```mermaid
stateDiagram-v2
[*] --> Unfrozen
Unfrozen --> Frozen : 调用 process() 等方法
Frozen --> Frozen : 保持冻结状态
note right of Frozen
冻结后无法解冻
需创建新处理器实例
end note
```

**Diagram sources**
- [index.js](file://lib/index.js#L576-L627)
- [index.js](file://lib/index.js#L664-L807)

### 冻结后的行为

- 禁止调用 `use()` 方法添加插件
- 禁止修改配置数据
- 允许执行处理操作
- 保证处理过程的一致性

**Section sources**
- [index.js](file://lib/index.js#L576-L627)

## 性能优化建议

### 避免重复创建

在循环中重复创建处理器会导致性能下降：

```mermaid
flowchart LR
Bad["循环内创建处理器"] --> Inefficient["低效: 每次都重新初始化"]
Good["预创建处理器"] --> Efficient["高效: 复用配置"]
style Bad fill:#FFCDD2,stroke:#C62828
style Good fill:#C8E6C9,stroke:#2E7D32
```

**Diagram sources**
- [index.js](file://lib/index.js#L1162-L1209)

### 最佳实践

1. **预创建处理器实例**
```javascript
// 推荐：预创建
const processor = unified().use(plugin)
for (const file of files) {
  await processor.process(file)
}
```

2. **合理使用同步方法**
```javascript
// 无异步插件时使用
const result = processor.processSync(input)
```

3. **批量处理**
```javascript
// 批量处理多个文件
await Promise.all(files.map(file => processor.process(file)))
```

**Section sources**
- [index.js](file://lib/index.js#L1162-L1209)

## 错误处理与生命周期

### 错误传播机制

```mermaid
flowchart TD
Start --> Parse
Parse --> |失败| Error["抛出解析错误"]
Parse --> Run
Run --> |失败| Error["传播转换错误"]
Run --> Stringify
Stringify --> |失败| Error["抛出编译错误"]
Stringify --> Success["返回成功结果"]
classDef error fill:#FFEBEE,stroke:#D32F2F;
class Error error;
```

**Diagram sources**
- [process.js](file://test/process.js#L1-L96)
- [process-sync.js](file://test/process-sync.js#L1-L81)

### 生命周期事件

- **开始处理**：冻结处理器，验证配置
- **解析阶段**：调用解析器生成语法树
- **转换阶段**：依次执行所有转换器
- **序列化阶段**：调用编译器生成最终输出
- **完成处理**：返回结果或传播错误

**Section sources**
- [process.js](file://test/process.js#L1-L96)
- [process-sync.js](file://test/process-sync.js#L1-L81)

## 结论

`process()` 和 `processSync()` 方法提供了统一、可靠的文本处理框架。通过封装 `parse` → `run` → `stringify` 三阶段流程，实现了从原始输入到最终输出的自动化转换。

关键要点：
- `process()` 支持异步处理，适用于复杂场景
- `processSync()` 提供同步接口，性能更优
- 处理器在首次处理时自动冻结，确保一致性
- 合理复用处理器实例可显著提升性能
- 完善的错误处理机制保障系统稳定性

开发者应根据具体需求选择合适的处理方式，并遵循性能优化建议，以构建高效、可靠的文本处理系统。