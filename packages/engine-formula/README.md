# @univerjs/engine-formula

[![npm version](https://img.shields.io/npm/v/@univerjs/engine-formula?style=flat-square)](https://npmjs.com/package/@univerjs/engine-formula)
[![license](https://img.shields.io/npm/l/@univerjs/engine-formula?style=flat-square)](https://npmjs.com/package/@univerjs/engine-formula)
[![downloads](https://img.shields.io/npm/dm/@univerjs/engine-formula?style=flat-square)](https://npmjs.com/package/@univerjs/engine-formula)

`@univerjs/engine-formula` 是 Univer 的公式运行时。它解析公式、注册函数与描述、管理依赖、计算结果，并提供共享的公式编辑器辅助工具。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/engine-formula` | `UniverEngineFormula` | 否 | 是 | 是 | 是 |

## 安装

```sh
pnpm add @univerjs/engine-formula
# or
npm install @univerjs/engine-formula
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假定该配置已完成。

```ts
import { UniverFormulaEnginePlugin } from '@univerjs/engine-formula';

univer.registerPlugin(UniverFormulaEnginePlugin);
```

插件集成可通过 DI 获取 `IFunctionService`，用工厂注册函数。每个工厂必须返回新的执行器，并可从目标计算上下文获取服务。

```ts
import { CustomFunction, IFunctionService } from '@univerjs/engine-formula';

function registerDouble(functions: IFunctionService) {
    return functions.registerFunctionFactories({
        name: 'DOUBLE',
        create: () => {
            const executor = new CustomFunction('DOUBLE');
            executor.calculateCustom = value => Number(value) * 2;
            return executor;
        },
    });
}
```

所有者销毁时，销毁返回的注册对象。被替换的注册对象销毁时不会移除其替代者。已有的 Facade 回调注册和已配置的函数类会自动保留其工厂。

### Worker 用法

主线程从 `@univerjs/engine-formula` 导入 `UniverFormulaEnginePlugin`。设置 `notExecuteFormula: true` 将计算委托给 worker。

Worker 入口从 `@univerjs/engine-formula/worker` 导入 `UniverFormulaEnginePlugin`：

```ts
import { UniverFormulaEnginePlugin } from '@univerjs/engine-formula/worker';

univer.registerPlugin(UniverFormulaEnginePlugin, { notExecuteFormula: false });
```

## 集成说明

- 为应用启用的每种语言，从 `@univerjs/engine-formula/locale/<language>` 加载多语言资源。
- 通过 Univer Facade API 使用本包时，导入 `@univerjs/engine-formula/facade`。
- 自定义计算引擎在发出完成信号前必须等待 `FormulaResultService`。`CalculateFormulaService` 的子类必须将该服务传给基类构造函数。
- `getFunctionRegistrations()` 返回完整的注册表引导数据，供独立运行时的 `functionRegistry` 使用。该选项会替换默认函数初始化，因此空注册表保持为空。旧版 `registerExecutors()` 仍可用于本地实例，但重建这些实例需要工厂注册。
- 工厂和回调是进程本地代码。请在执行公式的 worker 中注册；它们不会通过 RPC 序列化，也不会存入工作簿资源。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/engine-formula)
- [GitHub 仓库](https://github.com/dream-num/univer)