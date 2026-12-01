# @univerjs/sheets-hyper-link-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-hyper-link-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-hyper-link-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-hyper-link-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-hyper-link-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-hyper-link-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-hyper-link-ui)

`@univerjs/sheets-hyper-link-ui` 为 Univer Sheets 提供超链接菜单、对话框、渲染和交互 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-hyper-link-ui` | `UniverSheetsHyperLinkUi` | 是 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-hyper-link-ui
# or
npm install @univerjs/sheets-hyper-link-ui
```

## 使用

请先按对应文档类型的[集成配置](https://docs.univer.ai/)完成设置，包括所需的插件、样式和多语言资源。以下代码假设该配置已完成。

```ts
import '@univerjs/sheets-hyper-link-ui/lib/index.css';
import EnUS from '@univerjs/sheets-hyper-link-ui/locale/en-US';
import { UniverSheetsHyperLinkUIPlugin } from '@univerjs/sheets-hyper-link-ui';

univer.registerPlugin(UniverSheetsHyperLinkUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 集成说明

- 通过 Univer Facade API 使用本包时，请导入 `@univerjs/sheets-hyper-link-ui/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-hyper-link-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)