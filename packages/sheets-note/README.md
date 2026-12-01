# @univerjs/sheets-note

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-note?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-note)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-note?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-note)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-note?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-note)

`@univerjs/sheets-note` 为 Univer Sheets 提供单元格批注的核心模型和命令。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-note` | `UniverSheetsNote` | 否 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-note
# or
npm install @univerjs/sheets-note
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假设集成配置已完成。

```ts
import { UniverSheetsNotePlugin } from '@univerjs/sheets-note';

univer.registerPlugin(UniverSheetsNotePlugin);
```

## 集成说明

需要批注编辑 UI 时，请将此包与 `@univerjs/sheets-note-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-note/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-note)
- [GitHub 仓库](https://github.com/dream-num/univer)