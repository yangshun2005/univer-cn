# @univerjs/sheets-sort

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-sort?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-sort)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-sort?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-sort)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-sort?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-sort)

`@univerjs/sheets-sort` 为 Univer Sheets 提供核心排序模型、命令和服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-sort` | `UniverSheetsSort` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-sort
# 或
npm install @univerjs/sheets-sort
```

## 使用

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。下面的代码片段假设该配置已完成。

```ts
import { UniverSheetsSortPlugin } from '@univerjs/sheets-sort';

univer.registerPlugin(UniverSheetsSortPlugin);
```

## 集成说明

当用户需要排序菜单和面板时，请将此包与 `@univerjs/sheets-sort-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-sort/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-sort)
- [GitHub 仓库](https://github.com/dream-num/univer)