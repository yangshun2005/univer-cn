# @univerjs/sheets-drawing-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-drawing-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-drawing-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-drawing-ui)

`@univerjs/sheets-drawing-ui` 为 Univer Sheets 提供创建、选择、编辑和导出绘图对象的 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-drawing-ui` | `UniverSheetsDrawingUi` | 是 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-drawing-ui
# or
npm install @univerjs/sheets-drawing-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。下面的代码片段假设该配置已完成。

```ts
import '@univerjs/sheets-drawing-ui/lib/index.css';
import EnUS from '@univerjs/sheets-drawing-ui/locale/en-US';
import { UniverSheetsDrawingUIPlugin } from '@univerjs/sheets-drawing-ui';

univer.registerPlugin(UniverSheetsDrawingUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 集成说明

- 通过 Univer Facade API 使用本包时，导入 `@univerjs/sheets-drawing-ui/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-drawing-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)