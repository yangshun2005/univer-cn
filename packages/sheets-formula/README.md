# @univerjs/sheets-formula

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-formula?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-formula)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-formula?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-formula)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-formula?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-formula)

`@univerjs/sheets-formula` 将公式引擎接入 Univer Sheets，包含公式数据服务、依赖处理和感知工作表的计算。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-formula` | `UniverSheetsFormula` | 否 | 是 | 是 | 是 |

## 安装

```sh
pnpm add @univerjs/sheets-formula
# or
npm install @univerjs/sheets-formula
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需插件、样式和多语言资源。以下代码假定集成已完成。

```ts
import EnUS from '@univerjs/sheets-formula/locale/en-US';
import { UniverSheetsFormulaPlugin } from '@univerjs/sheets-formula';

univer.registerPlugin(UniverSheetsFormulaPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

主线程插件类：

- `UniverSheetsFormulaPlugin`

### Worker 用法

在主线程中，从 `@univerjs/sheets-formula` 导入 `UniverSheetsFormulaPlugin`。设置 `notExecuteFormula: true` 可将计算委托给 Worker。

在 Worker 入口中，从 `@univerjs/sheets-formula/worker` 导入 `UniverRemoteSheetsFormulaPlugin`：

```ts
import { UniverRemoteSheetsFormulaPlugin } from '@univerjs/sheets-formula/worker';

univer.registerPlugin(UniverRemoteSheetsFormulaPlugin);
```

## 集成说明

在添加公式 UI 包之前，先将本包与 `@univerjs/engine-formula` 和 `@univerjs/sheets` 一起注册。
- 通过 Univer Facade API 使用本包时，导入 `@univerjs/sheets-formula/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-formula)
- [GitHub 仓库](https://github.com/dream-num/univer)