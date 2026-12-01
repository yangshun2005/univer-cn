# @univerjs/sheets-thread-comment

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-thread-comment)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-thread-comment)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-thread-comment)

`@univerjs/sheets-thread-comment` 将共享的线程评论接入 Univer Sheets，并提供表格专属的评论服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-thread-comment` | `UniverSheetsThreadComment` | 否 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-thread-comment
# or
npm install @univerjs/sheets-thread-comment
```

## 使用

请先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import { UniverSheetsThreadCommentPlugin } from '@univerjs/sheets-thread-comment';

univer.registerPlugin(UniverSheetsThreadCommentPlugin);
```

## 集成说明

当用户需要在表格中使用评论 UI 时，请将此包与 `@univerjs/sheets-thread-comment-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-thread-comment/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-thread-comment)
- [GitHub 仓库](https://github.com/dream-num/univer)