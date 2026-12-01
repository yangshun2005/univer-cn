# @univerjs/docs-drawing-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-drawing-ui)
[![license](https://img.shields.io/npm/l/@univerjs/docs-drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-drawing-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-drawing-ui)

`@univerjs/docs-drawing-ui` 为 Univer Docs 提供创建、选择、编辑和渲染绘图对象的用户界面。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-drawing-ui` | `UniverDocsDrawingUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-drawing-ui
# or
npm install @univerjs/docs-drawing-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码片段假设配置已完成。

```ts
import '@univerjs/docs-drawing-ui/lib/index.css';
import EnUS from '@univerjs/docs-drawing-ui/locale/en-US';
import { UniverDocsDrawingUIPlugin } from '@univerjs/docs-drawing-ui';

univer.registerPlugin(UniverDocsDrawingUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-drawing-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)