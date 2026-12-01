# @univerjs/drawing

[![npm version](https://img.shields.io/npm/v/@univerjs/drawing?style=flat-square)](https://npmjs.com/package/@univerjs/drawing)
[![license](https://img.shields.io/npm/l/@univerjs/drawing?style=flat-square)](https://npmjs.com/package/@univerjs/drawing)
[![downloads](https://img.shields.io/npm/dm/@univerjs/drawing?style=flat-square)](https://npmjs.com/package/@univerjs/drawing)

`@univerjs/drawing` 提供共享的绘图数据模型、服务和命令，供 Docs、Sheets 及其他支持绘图的界面使用。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/drawing` | `UniverDrawing` | 否 | 否 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/drawing
# or
npm install @univerjs/drawing
```

## 使用

请先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码片段假设该配置已完成。

```ts
import { UniverDrawingPlugin } from '@univerjs/drawing';

univer.registerPlugin(UniverDrawingPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/drawing)
- [GitHub 仓库](https://github.com/dream-num/univer)