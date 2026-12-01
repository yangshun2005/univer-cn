# @univerjs/watermark

[![npm version](https://img.shields.io/npm/v/@univerjs/watermark?style=flat-square)](https://npmjs.com/package/@univerjs/watermark)
[![license](https://img.shields.io/npm/l/@univerjs/watermark?style=flat-square)](https://npmjs.com/package/@univerjs/watermark)
[![downloads](https://img.shields.io/npm/dm/@univerjs/watermark?style=flat-square)](https://npmjs.com/package/@univerjs/watermark)

`@univerjs/watermark` 通过渲染引擎为 Univer 文档和表格添加可配置的水印渲染。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/watermark` | `UniverWatermark` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/watermark
# or
npm install @univerjs/watermark
```

## 使用

先按对应文档类型的[集成配置](https://docs.univer.ai/)完成设置，包括所需的插件、样式和语言资源。以下代码片段假设该配置已完成。

```ts
import { UniverWatermarkPlugin } from '@univerjs/watermark';

univer.registerPlugin(UniverWatermarkPlugin);
```

## 集成说明

- 通过 Univer Facade API 使用本包时，需导入 `@univerjs/watermark/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/watermark)
- [GitHub 仓库](https://github.com/dream-num/univer)