# @univerjs/sheets-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-ui)

`@univerjs/sheets-ui` 为 Univer Sheets 提供主要的电子表格 UI 层，包括选区、菜单、剪贴板、公式栏集成和渲染交互服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-ui` | `UniverSheetsUi` | 是 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-ui
# or
npm install @univerjs/sheets-ui
```

## 使用

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/sheets-ui/lib/index.css';
import EnUS from '@univerjs/sheets-ui/locale/en-US';
import { UniverSheetsUIPlugin } from '@univerjs/sheets-ui';

univer.registerPlugin(UniverSheetsUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

导出的插件类：

- `UniverSheetsUIPlugin`
- `UniverSheetsMobileUIPlugin`

## 集成说明

- 通过 Univer Facade API 使用本包时，需导入 `@univerjs/sheets-ui/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)