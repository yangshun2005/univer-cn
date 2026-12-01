# @univerjs/sheets-data-validation-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-data-validation-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-data-validation-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-data-validation-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-data-validation-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-data-validation-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-data-validation-ui)

`@univerjs/sheets-data-validation-ui` 为 Univer Sheets 提供数据验证菜单、对话框、下拉框及验证 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-data-validation-ui` | `UniverSheetsDataValidationUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-data-validation-ui
# or
npm install @univerjs/sheets-data-validation-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设集成配置已完成。

```ts
import '@univerjs/sheets-data-validation-ui/lib/index.css';
import EnUS from '@univerjs/sheets-data-validation-ui/locale/en-US';
import { UniverSheetsDataValidationUIPlugin } from '@univerjs/sheets-data-validation-ui';

univer.registerPlugin(UniverSheetsDataValidationUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

导出的插件类：

- `UniverSheetsDataValidationUIPlugin`
- `UniverSheetsDataValidationMobileUIPlugin`

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-data-validation-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)