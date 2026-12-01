# @univerjs/sheets-crosshair-highlight

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-crosshair-highlight?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-crosshair-highlight)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-crosshair-highlight?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-crosshair-highlight)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-crosshair-highlight?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-crosshair-highlight)

`@univerjs/sheets-crosshair-highlight` 为 Univer Sheets 的活动行和活动列添加十字高亮。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-crosshair-highlight` | `UniverSheetsCrosshairHighlight` | 是 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-crosshair-highlight
# or
npm install @univerjs/sheets-crosshair-highlight
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码片段假设集成配置已完成。

```ts
import '@univerjs/sheets-crosshair-highlight/lib/index.css';
import EnUS from '@univerjs/sheets-crosshair-highlight/locale/en-US';
import { UniverSheetsCrosshairHighlightPlugin } from '@univerjs/sheets-crosshair-highlight';

univer.registerPlugin(UniverSheetsCrosshairHighlightPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 集成说明

- 通过 Univer Facade API 使用本包时，导入 `@univerjs/sheets-crosshair-highlight/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-crosshair-highlight)
- [GitHub 仓库](https://github.com/dream-num/univer)