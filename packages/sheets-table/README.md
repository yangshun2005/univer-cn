# @univerjs/sheets-table

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-table?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-table)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-table?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-table)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-table?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-table)

`@univerjs/sheets-table` 为 Univer Sheets 中的结构化表格数据绑定提供核心表格模型和命令。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-table` | `UniverSheetsTable` | 否 | 是 | 是 | 是 |

## 安装

```sh
pnpm add @univerjs/sheets-table
# or
npm install @univerjs/sheets-table
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假设集成配置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverSheetsTablePlugin } from '@univerjs/sheets-table';
import EnUS from '@univerjs/sheets-table/locale/en-US';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(EnUS),
    },
});

univer.registerPlugin(UniverSheetsTablePlugin);
```

### Worker 用法

在主线程中，从 `@univerjs/sheets-table` 导入 `UniverSheetsTablePlugin`。

在 Worker 入口中，从 `@univerjs/sheets-table/worker` 导入 `UniverSheetsTablePlugin`：

```ts
import { UniverSheetsTablePlugin } from '@univerjs/sheets-table/worker';

univer.registerPlugin(UniverSheetsTablePlugin);
```

## 集成说明

当用户需要在表格 UI 中使用表格控件时，请将此包与 `@univerjs/sheets-table-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，导入 `@univerjs/sheets-table/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-table)
- [GitHub 仓库](https://github.com/dream-num/univer)