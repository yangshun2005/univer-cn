# @univerjs/sheets-formula-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-formula-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-formula-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-formula-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-formula-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-formula-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-formula-ui)

`@univerjs/sheets-formula-ui` 为 Univer Sheets 提供公式编辑 UI，包括公式输入、建议、高亮和区域选择。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-formula-ui` | `UniverSheetsFormulaUi` | 是 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-formula-ui
# or
npm install @univerjs/sheets-formula-ui
```

## 使用

请先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/sheets-formula-ui/lib/index.css';
import EnUS from '@univerjs/sheets-formula-ui/locale/en-US';
import { UniverSheetsFormulaUIPlugin } from '@univerjs/sheets-formula-ui';

univer.registerPlugin(UniverSheetsFormulaUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 集成说明

- 通过 Univer Facade API 使用本包时，请导入 `@univerjs/sheets-formula-ui/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-formula-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)