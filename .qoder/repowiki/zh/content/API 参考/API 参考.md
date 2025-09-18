# API 参考

<cite>
**本文档中引用的文件**   
- [index.d.ts](file://index.d.ts)
- [lib/index.js](file://lib/index.js)
- [lib/callable-instance.js](file://lib/callable-instance.js)
</cite>

## 目录
1. [unified() 函数](#unified-函数)
2. [Processor 类](#processor-类)
3. [use() 方法](#use-方法)
4. [data() 方法](#data-方法)
5. [parse()、run()、stringify()、process() 方法](#parserunstringifyprocess-方法)
6. [callable-instance.js 实现](#callable-instancejs-实现)
7. [TypeScript 类型推断](#typescript-类型推断)

## unified() 函数

`unified()` 函数用于创建一个新的处理器实例。该函数返回一个已冻结的处理器，可用于配置解析器、编译器和插件。

**Section sources**
- [lib/index.js](file://lib/index.js#L1196)

## Processor 类

`Processor` 类是统一处理系统的核心，继承自 `CallableInstance`，提供了处理文本到语法树再到输出的完整流程控制。

```mermaid
classDiagram
class Processor {
+Compiler : Compiler | undefined
+Parser : Parser | undefined
+attachers : Array<PluginTuple<Array<unknown>>>
+compiler : Compiler | undefined
+freezeIndex : number
+frozen : boolean | undefined
+namespace : Data
+parser : Parser | undefined
+transformers : Pipeline
+copy() : Processor
+data(key : string, value : any) : Processor
+data(key : Data) : Processor
+data(key : string) : any
+data() : Data
+freeze() : Processor
+parse(file : Compatible | undefined) : Node
+process(file : Compatible | undefined, done : ProcessCallback) : Promise<VFile>
+processSync(file : Compatible | undefined) : VFile
+run(tree : Node, file : Compatible | undefined, done : RunCallback) : Promise<Node>
+runSync(tree : Node, file : Compatible | undefined) : Node
+stringify(tree : Node, file : Compatible | undefined) : CompileResult
+use(value : PluggableList | Plugin | Preset | null | undefined, ...parameters : unknown) : Processor
}
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L371-L1166)

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)

## use() 方法

`use()` 方法用于配置处理器使用的插件、插件列表或预设。支持三种形式：

1. **插件形式**：`.use(plugin, options)`
2. **元组形式**：`.use([plugin, options])`
3. **预设形式**：`.use({plugins: [...], settings: {...}})`

当处理器已使用某个插件时，再次调用 `use()` 会合并配置而非重复添加。

**Section sources**
- [lib/index.js](file://lib/index.js#L1058-L1166)

## data() 方法

`data()` 方法用于配置处理器的共享信息，支持读写模式：

- **设置模式**：`data(key, value)` 或 `data(dataset)`
- **获取模式**：`data(key)` 或 `data()`

信息存储在对象中，可用于在多个插件间共享数据（如HTML自闭合元素列表）。

**Section sources**
- [lib/index.js](file://lib/index.js#L548-L599)

## parse()、run()、stringify()、process() 方法

这些方法提供了同步与异步版本的差异：

### parse() 方法
```mermaid
flowchart TD
Start([parse 开始]) --> Freeze["冻结处理器"]
Freeze --> Validate["验证解析器存在"]
Validate --> Execute["执行解析器"]
Execute --> Return["返回语法树"]
Return --> End([parse 结束])
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L601-L617)

### run() 与 runSync() 方法
```mermaid
sequenceDiagram
participant Processor as 处理器
participant Transformers as 变换器管道
participant Callback as 回调函数
Processor->>Processor : run(tree, file, done)
Processor->>Processor : 冻结处理器
alt 同步模式
Processor->>Transformers : runSync(tree, file)
Transformers-->>Processor : 返回变换后的树
Processor->>Processor : 返回结果
else 异步模式
Processor->>Transformers : run(tree, file, callback)
Transformers-->>Callback : 调用回调
Callback->>Processor : 处理结果
Processor->>Processor : 返回Promise
end
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L880-L977)

### stringify() 方法
```mermaid
flowchart TD
Start([stringify 开始]) --> Freeze["冻结处理器"]
Freeze --> Validate["验证编译器存在"]
Validate --> Assert["断言语法树有效"]
Assert --> Execute["执行编译器"]
Execute --> Return["返回编译结果"]
Return --> End([stringify 结束])
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L1036-L1056)

### process() 与 processSync() 方法
```mermaid
sequenceDiagram
participant Process as process
participant Parse as parse
participant Run as run
participant Stringify as stringify
Process->>Parse : 解析输入
Parse-->>Process : 得到语法树
Process->>Run : 运行变换器
Run-->>Process : 得到变换后的树
Process->>Stringify : 编译结果
Stringify-->>Process : 得到最终输出
Process->>Process : 设置file.value或file.result
Process-->>调用者 : 返回处理结果
```

**Diagram sources **
- [lib/index.js](file://lib/index.js#L619-L878)

## callable-instance.js 实现

`callable-instance.js` 实现了处理器实例的函数调用语法糖，使得处理器实例可以直接作为函数调用。

```mermaid
classDiagram
class CallableInstance {
+property : string
+self : any
+constr : any
+proto : any
+value : any
+apply : function
+Object.setPrototypeOf(apply, proto)
}
```

**Diagram sources **
- [lib/callable-instance.js](file://lib/callable-instance.js#L0-L29)

**Section sources**
- [lib/callable-instance.js](file://lib/callable-instance.js#L0-L29)

## TypeScript 类型推断

基于 `index.d.ts` 中的泛型定义，TypeScript 下的类型推断机制如下：

```mermaid
erDiagram
COMPILE_RESULT_MAP {
string string
Uint8Array Uint8Array
}
DATA {
settings Settings | undefined
}
SETTINGS {
[emptyObjectSymbol] never
}
PROCESSOR {
ParseTree Node | undefined
HeadTree Node | undefined
TailTree Node | undefined
CompileTree Node | undefined
CompileResult CompileResults | undefined
}
COMPILE_RESULT_MAP ||--o{ PROCESSOR : "编译结果"
DATA ||--o{ PROCESSOR : "数据"
SETTINGS ||--o{ DATA : "设置"
```

**Diagram sources **
- [index.d.ts](file://index.d.ts#L0-L106)

**Section sources**
- [index.d.ts](file://index.d.ts#L0-L106)