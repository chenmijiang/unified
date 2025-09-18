# use() 方法详解

<cite>
**本文档中引用的文件**   
- [lib/index.js](file://lib/index.js)
- [index.d.ts](file://index.d.ts)
- [test/use.js](file://test/use.js)
</cite>

## 目录
1. [简介](#简介)
2. [use() 方法支持的三种形式](#use-方法支持的三种形式)
3. [插件注册与处理器冻结机制](#插件注册与处理器冻结机制)
4. [代码示例](#代码示例)
5. [TypeScript 类型安全与泛型约束](#typescript-类型安全与泛型约束)
6. [结论](#结论)

## 简介
`use()` 方法是 unified 处理器的核心配置机制，用于注册插件、预设和相关配置。该方法支持三种主要形式：插件函数、插件元组 `[plugin, options]` 和预设 `{plugins: [...], settings: {...}}`。这些插件在处理器调用 `freeze()` 方法时才被实际执行，确保了配置的最终性和一致性。

## use() 方法支持的三种形式
`use()` 方法允许通过多种方式注册插件或配置，主要包括以下三种形式：

1. **插件函数**：直接传递一个函数作为插件，该函数接收处理器实例（`this`）和可选参数。
2. **插件元组**：以数组形式 `[plugin, options]` 传递插件及其配置参数。
3. **预设对象**：传递一个包含 `plugins` 和 `settings` 字段的对象，用于批量注册多个插件并设置共享配置。

这些形式提供了灵活的配置能力，同时保持类型安全和语义清晰。

**Section sources**
- [lib/index.js](file://lib/index.js#L1033-L1160)
- [index.d.ts](file://index.d.ts#L1-L106)

## 插件注册与处理器冻结机制
`use()` 方法通过 `this.attachers` 数组收集所有插件配置。当处理器尚未冻结时，每次调用 `use()` 都会将插件信息推入 `attachers` 数组中。真正的插件执行发生在 `freeze()` 方法被调用时。

在 `freeze()` 方法中，系统遍历 `attachers` 数组，依次调用每个插件函数，并将其返回的 transformer 添加到处理器的 `transformers` 管道中。此机制确保插件仅在处理器冻结后才生效，防止运行时意外修改处理流程。

此外，`freeze()` 方法还处理插件的去重与配置合并逻辑。如果同一插件被多次注册，后续调用会覆盖或合并之前的配置，保证最终配置的一致性。

```mermaid
flowchart TD
Start([调用 use()]) --> CheckFrozen{"处理器已冻结?"}
CheckFrozen --> |否| AddToAttachers["添加到 this.attachers"]
CheckFrozen --> |是| ThrowError["抛出错误: Cannot call `use` on a frozen processor"]
AddToAttachers --> End1([等待 freeze()])
CallFreeze([调用 freeze()]) --> IsFrozen{"已冻结?"}
IsFrozen --> |是| ReturnProcessor["返回当前处理器"]
IsFrozen --> |否| SetFrozen["标记为冻结"]
SetFrozen --> LoopAttachers["遍历 attachers 数组"]
LoopAttachers --> GetPlugin["获取插件及参数"]
GetPlugin --> CallPlugin["调用插件函数"]
CallPlugin --> GetTransformer["获取返回的 transformer"]
GetTransformer --> AddToPipeline["添加到 transformers 管道"]
AddToPipeline --> NextPlugin
NextPlugin[{"还有更多插件?"}] --> |是| LoopAttachers
NextPlugin --> |否| CompleteFreeze["完成冻结"]
CompleteFreeze --> End2([处理器就绪])
```

**Diagram sources**
- [lib/index.js](file://lib/index.js#L576-L627)
- [lib/index.js](file://lib/index.js#L1108-L1160)

**Section sources**
- [lib/index.js](file://lib/index.js#L406-L457)
- [lib/index.js](file://lib/index.js#L576-L627)

## 代码示例
以下是 `use()` 方法的典型使用示例，展示如何注册不同类型的插件。

### 注册 transformer 插件
```js
processor.use(function myTransformer() {
  return function (tree, file) {
    // 修改语法树
    tree.children.push({type: 'text', value: ' (modified)'});
  };
});
```

### 注册 parser 插件
```js
processor.use(function myParser() {
  this.parser = function (doc) {
    return {type: 'root', children: [{type: 'text', value: doc}]};
  };
});
```

### 注册 compiler 插件
```js
processor.use(function myCompiler() {
  this.compiler = function (tree) {
    return String(tree.children[0].value).toUpperCase();
  };
});
```

### 使用插件元组形式
```js
processor.use([myTransformer, {option: true}]);
```

### 使用预设形式
```js
processor.use({
  settings: {position: false},
  plugins: [
    myParser,
    [myTransformer, {option: true}],
    myCompiler
  ]
});
```

**Section sources**
- [test/use.js](file://test/use.js#L0-L799)
- [readme.md](file://readme.md#L1080-L1313)

## TypeScript 类型安全与泛型约束
在 TypeScript 环境下，`use()` 方法通过 `index.d.ts` 中定义的 `Plugin`、`PluginTuple` 和 `Preset` 类型提供严格的类型检查和泛型约束。

- `Plugin<Parameters, Input, Output>`：定义插件函数的签名，确保输入输出类型正确。
- `PluginTuple<Parameters, Input, Output>`：表示插件与其参数的元组结构。
- `Preset`：定义预设对象的结构，包含 `plugins` 列表和 `settings` 配置。

这些类型确保插件的输入输出类型在编译期得到验证，避免运行时类型错误。例如，parser 插件必须接收 `string` 输入并产生 `Node` 输出，而 compiler 插件则相反。

```mermaid
classDiagram
class Plugin~Parameters, Input, Output~ {
+call(this : Processor, ...parameters : Parameters) : Transformer~Input, Output~ | void
}
class PluginTuple~Parameters, Input, Output~ {
+0 : Plugin~Parameters, Input, Output~
+1..n : Parameters
}
class Preset {
+plugins : PluggableList
+settings : Settings
}
class Processor {
+attachers : PluginTuple~any[]~
+use(value : Pluggable, ...parameters : any[]) : Processor
+freeze() : Processor
}
Processor --> Plugin : "通过 use() 注册"
Processor --> PluginTuple : "存储于 attachers"
Processor --> Preset : "通过 use() 应用"
Plugin <.. PluginTuple : "元组首项"
```

**Diagram sources**
- [index.d.ts](file://index.d.ts#L1-L106)
- [lib/index.js](file://lib/index.js#L1033-L1160)

**Section sources**
- [index.d.ts](file://index.d.ts#L1-L106)
- [readme.md](file://readme.md#L1472-L1546)

## 结论
`use()` 方法是 unified 架构中实现插件化和可扩展性的关键。它通过延迟执行机制（在 `freeze()` 时调用插件）确保配置的稳定性和可预测性。结合 `attachers` 数组的收集机制和 TypeScript 的强类型支持，开发者可以安全、灵活地构建复杂的处理管道。理解这一机制对于正确使用和扩展 unified 生态系统至关重要。