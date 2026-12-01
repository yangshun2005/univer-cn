# @univerjs/sheets-note-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-note-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-note-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-note-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-note-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-note-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-note-ui)

`@univerjs/sheets-note-ui` 为 Univer Sheets 提供查看和编辑单元格备注的 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-note-ui` | `UniverSheetsNoteUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-note-ui
# or
npm install @univerjs/sheets-note-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/sheets-note-ui/lib/index.css';
import EnUS from '@univerjs/sheets-note-ui/locale/en-US';
import { UniverSheetsNoteUIPlugin } from '@univerjs/sheets-note-ui';

univer.registerPlugin(UniverSheetsNoteUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-note-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)