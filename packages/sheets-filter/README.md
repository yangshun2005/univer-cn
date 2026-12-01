# @univerjs/sheets-filter

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-filter?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-filter)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-filter?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-filter)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-filter?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-filter)

`@univerjs/sheets-filter` 为 Univer Sheets 提供核心筛选模型、命令和服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-filter` | `UniverSheetsFilter` | 否 | 是 | 是 | 是 |

## 安装

```sh
pnpm add @univerjs/sheets-filter
# or
npm install @univerjs/sheets-filter
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设配置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverSheetsFilterPlugin } from '@univerjs/sheets-filter';
import EnUS from '@univerjs/sheets-filter/locale/en-US';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(EnUS),
    },
});

univer.registerPlugin(UniverSheetsFilterPlugin);
```

### Worker 用法

主线程中从 `@univerjs/sheets-filter` 导入 `UniverSheetsFilterPlugin`。

Worker 入口中从 `@univerjs/sheets-filter/worker` 导入 `UniverSheetsFilterPlugin`：

```ts
import { UniverSheetsFilterPlugin } from '@univerjs/sheets-filter/worker';

univer.registerPlugin(UniverSheetsFilterPlugin);
```

## 集成说明

需要筛选菜单和面板时，请将本包与 `@univerjs/sheets-filter-ui` 配合使用。
- 通过 Univer Facade API 使用本包时，导入 `@univerjs/sheets-filter/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-filter)
- [GitHub 仓库](https://github.com/dream-num/univer)