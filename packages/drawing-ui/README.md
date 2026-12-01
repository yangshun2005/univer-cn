# @univerjs/drawing-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/drawing-ui)
[![license](https://img.shields.io/npm/l/@univerjs/drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/drawing-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/drawing-ui?style=flat-square)](https://npmjs.com/package/@univerjs/drawing-ui)

`@univerjs/drawing-ui` 提供通用的绘图 UI 服务和组件，供文档或表格专用的绘图包在其上构建。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/drawing-ui` | `UniverDrawingUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/drawing-ui
# or
npm install @univerjs/drawing-ui
```

## 使用

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/drawing-ui/lib/index.css';
import EnUS from '@univerjs/drawing-ui/locale/en-US';
import { UniverDrawingUIPlugin } from '@univerjs/drawing-ui';

univer.registerPlugin(UniverDrawingUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/drawing-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)