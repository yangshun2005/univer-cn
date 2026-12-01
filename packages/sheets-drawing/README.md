# @univerjs/sheets-drawing

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-drawing?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-drawing)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-drawing?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-drawing)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-drawing?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-drawing)

`@univerjs/sheets-drawing` 将共享绘图模型接入 Univer Sheets，使工作表可以承载绘图对象。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-drawing` | `UniverSheetsDrawing` | 否 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-drawing
# or
npm install @univerjs/sheets-drawing
```

## 使用

请先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。下方代码假设集成配置已完成。

```ts
import { UniverSheetsDrawingPlugin } from '@univerjs/sheets-drawing';

univer.registerPlugin(UniverSheetsDrawingPlugin);
```

## 集成说明

当用户需要在表格 UI 中进行绘图交互时，请将此包与 `@univerjs/sheets-drawing-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-drawing/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-drawing)
- [GitHub 仓库](https://github.com/dream-num/univer)