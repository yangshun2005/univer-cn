# @univerjs/sheets-table-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-table-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-table-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-table-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-table-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-table-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-table-ui)

`@univerjs/sheets-table-ui` 为 Univer Sheets 提供表格 UI 交互，包括表格相关工作流的菜单和控件。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-table-ui` | `UniverSheetsTableUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-table-ui
# or
npm install @univerjs/sheets-table-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/sheets-table-ui/lib/index.css';
import EnUS from '@univerjs/sheets-table-ui/locale/en-US';
import { UniverSheetsTableUIPlugin } from '@univerjs/sheets-table-ui';

univer.registerPlugin(UniverSheetsTableUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-table-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)