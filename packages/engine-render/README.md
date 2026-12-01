# @univerjs/engine-render

[![npm version](https://img.shields.io/npm/v/@univerjs/engine-render?style=flat-square)](https://npmjs.com/package/@univerjs/engine-render)
[![license](https://img.shields.io/npm/l/@univerjs/engine-render?style=flat-square)](https://npmjs.com/package/@univerjs/engine-render)
[![downloads](https://img.shields.io/npm/dm/@univerjs/engine-render?style=flat-square)](https://npmjs.com/package/@univerjs/engine-render)

`@univerjs/engine-render` 是 Univer 的 Canvas 渲染引擎，负责文档布局、渲染图元、交互层、滚动和缩放。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/engine-render` | `UniverEngineRender` | 否 | 否 | 否 | 是 |

## 安装

```sh
pnpm add @univerjs/engine-render
# or
npm install @univerjs/engine-render
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import { UniverRenderEnginePlugin } from '@univerjs/engine-render';

univer.registerPlugin(UniverRenderEnginePlugin);
```

### Worker 用法

主线程从 `@univerjs/engine-render` 导入 `UniverRenderEnginePlugin`。

Worker 入口从 `@univerjs/engine-render/worker` 导入 `DocumentLayoutSession`：

```ts
import { DocumentLayoutSession } from '@univerjs/engine-render/worker';
```

`DocumentLayoutSession` 是布局工具，不是插件。Docs 布局 Worker 请使用 [Docs Worker 配置](../docs/README.md#worker-usage)，由它管理会话生命周期。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/engine-render)
- [GitHub 仓库](https://github.com/dream-num/univer)