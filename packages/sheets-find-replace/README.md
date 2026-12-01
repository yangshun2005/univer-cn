# @univerjs/sheets-find-replace

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-find-replace?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-find-replace)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-find-replace?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-find-replace)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-find-replace?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-find-replace)

`@univerjs/sheets-find-replace` 将共享的查找替换能力扩展到 Univer Sheets 中的工作表。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-find-replace` | `UniverSheetsFindReplace` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-find-replace
# or
npm install @univerjs/sheets-find-replace
```

## 使用

请先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。下面的代码片段假设该配置已完成。

```ts
import { UniverSheetsFindReplacePlugin } from '@univerjs/sheets-find-replace';

univer.registerPlugin(UniverSheetsFindReplacePlugin);
```

## 集成说明

将此包与 `@univerjs/find-replace` 配合使用，可在 Univer 各界面间共享查找替换基础设施。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-find-replace/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-find-replace)
- [GitHub 仓库](https://github.com/dream-num/univer)