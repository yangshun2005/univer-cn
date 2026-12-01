# @univerjs/docs-drawing

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-drawing?style=flat-square)](https://npmjs.com/package/@univerjs/docs-drawing)
[![license](https://img.shields.io/npm/l/@univerjs/docs-drawing?style=flat-square)](https://npmjs.com/package/@univerjs/docs-drawing)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-drawing?style=flat-square)](https://npmjs.com/package/@univerjs/docs-drawing)

`@univerjs/docs-drawing` 将通用绘图模型接入 Univer Docs，使文档能够承载和管理绘图对象。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-drawing` | `UniverDocsDrawing` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-drawing
# or
npm install @univerjs/docs-drawing
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假设配置已完成。

```ts
import { UniverDocsDrawingPlugin } from '@univerjs/docs-drawing';

univer.registerPlugin(UniverDocsDrawingPlugin);
```

## 集成说明

- 通过 Univer Facade API 使用本包时，需导入 `@univerjs/docs-drawing/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-drawing)
- [GitHub 仓库](https://github.com/dream-num/univer)