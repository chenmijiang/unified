# Processor 配置 API

<cite>
**本文档中引用的文件**  
- [index.d.ts](file://index.d.ts)
- [lib/index.js](file://lib/index.js)
- [test/use.js](file://test/use.js)
- [test/data.js](file://test/data.js)
- [test/freeze.js](file://test/freeze.js)
</cite>

## 目录
1. [use() 方法](#use-方法)
2. [data() 方法](#data-方法)
3. [freeze() 方法](#freeze-方法)
4. [TypeScript 类型安全机制](#typescript-类型安全机制)

## use() 方法

`use()` 方法用于配置处理器以使用插件、插件列表或预设。该方法支持三种形式：插件函数、插件元组 `[plugin, options]` 和预设 `{plugins: [...], settings: {...}}`。

### 插件函数
插件函数是最简单的形式，直接传递一个函数作为插件。

```js
processor.use(pluginFunction)
```

### 插件元组
插件元组允许为插件传递选项，形式为 `[plugin, options]`。

```js
processor.use([pluginFunction, options])
```

### 预设
预设是一个包含插件列表和设置的对象，形式为 `{plugins: [...], settings: {...}}`。

```js
processor.use({
  plugins: [plugin1, [plugin2, options]],
  settings: {position: false}
})
```

当处理器已经使用某个插件时，之前的插件配置会根据传入的选项进行更改，插件不会被添加两次。

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)
- [test/use.js](file://test/use.js#L0-L799)

## data() 方法

`data()` 方法用于配置处理器以使用对所有插件可用的信息。信息存储在对象中。通常，选项可以提供给特定插件，但有时让多个插件共享信息是有意义的。例如，需要在所有阶段使用的自闭合 HTML 元素列表。

### 获取和设置数据
`data()` 方法可以用于获取和设置数据。当没有参数时，返回整个数据集；当只有一个参数时，返回该键的值；当有两个参数时，设置该键的值。

```js
const processor = unified().data('alpha', 'bravo')

processor.data('alpha') // => 'bravo'

processor.data() // => {alpha: 'bravo'}

processor.data({charlie: 'delta'})

processor.data() // => {charlie: 'delta'}
```

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)
- [test/data.js](file://test/data.js#L0-L55)

## freeze() 方法

`freeze()` 方法用于冻结处理器。冻结的处理器旨在被扩展而不是直接配置。一旦处理器被冻结，就无法解冻。可以通过调用处理器创建具有相同工作方式的新处理器。

### 冻结处理器
处理器可以通过显式调用 `.freeze()` 来冻结。当调用 `.parse()`、`.run()`、`.runSync()`、`.stringify()`、`.process()` 或 `.processSync()` 时，处理器会自动冻结。

```js
processor.freeze()
```

**Section sources**
- [lib/index.js](file://lib/index.js#L371-L1166)
- [test/freeze.js](file://test/freeze.js#L0-L237)

## TypeScript 类型安全机制

结合 `index.d.ts` 中的泛型定义，说明 TypeScript 下的类型安全机制，如 `Plugin`、`Preset` 等接口的约束。

### Plugin 接口
`Plugin` 接口定义了插件的类型，包括插件参数、输入和输出类型。

```ts
type Plugin<
  PluginParameters extends unknown[] = [],
  Input extends Node | string | undefined = Node,
  Output = Input
> = (
  this: Processor,
  ...parameters: PluginParameters
) => Input extends string // Parser.
  ? Output extends Node | undefined
    ? undefined | void
    : never
  : Output extends CompileResults // Compiler.
  ? Input extends Node | undefined
    ? undefined | void
    : never
  : // Inspect/transform.
      | Transformer<
          Input extends Node ? Input : Node,
          Output extends Node ? Output : Node
        >
      | undefined
      | void
```

### Preset 接口
`Preset` 接口定义了预设的类型，包括插件列表和设置。

```ts
interface Preset {
  plugins?: PluggableList | undefined
  settings?: Settings | undefined
}
```

**Section sources**
- [index.d.ts](file://index.d.ts#L0-L106)
- [lib/index.js](file://lib/index.js#L371-L1166)