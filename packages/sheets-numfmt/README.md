# @univerjs/sheets-numfmt

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-numfmt?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-numfmt)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-numfmt?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-numfmt)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-numfmt?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-numfmt)

`@univerjs/sheets-numfmt` 为 Univer Sheets 提供核心数字格式服务和命令。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-numfmt` | `UniverSheetsNumfmt` | 否 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-numfmt
# 或
npm install @univerjs/sheets-numfmt
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成已完成。

```ts
import { UniverSheetsNumfmtPlugin } from '@univerjs/sheets-numfmt';

univer.registerPlugin(UniverSheetsNumfmtPlugin);
```

## 集成说明

需要数字格式菜单和编辑器时，请将此包与 `@univerjs/sheets-numfmt-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，导入 `@univerjs/sheets-numfmt/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-numfmt)
- [GitHub 仓库](https://github.com/dream-num/univer)