# @univerjs/docs

[![npm version](https://img.shields.io/npm/v/@univerjs/docs?style=flat-square)](https://npmjs.com/package/@univerjs/docs)
[![license](https://img.shields.io/npm/l/@univerjs/docs?style=flat-square)](https://npmjs.com/package/@univerjs/docs)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs?style=flat-square)](https://npmjs.com/package/@univerjs/docs)

`@univerjs/docs` 提供 Univer Docs 的文档数据模型和核心富文本操作，不依赖 UI 层。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言资源 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs` | `UniverDocs` | 否 | 否 | 是 | 是 |

## 安装

```sh
pnpm add @univerjs/docs
# or
npm install @univerjs/docs
```

## 使用

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。下面的代码片段假设该配置已完成。

```ts
import { UniverDocsPlugin } from '@univerjs/docs';

univer.registerPlugin(UniverDocsPlugin);
```

### Worker 用法

在主线程中，从 `@univerjs/docs` 导入 `UniverDocsLayoutWorkerPlugin`。将其与 `UniverDocsPlugin` 一同注册，并将 `workerFactory` 设为创建布局 Worker 的函数。

在 Worker 入口中，从 `@univerjs/docs/worker` 导入 `UniverDocsWorkerPlugin`：

```ts
import { UniverDocsWorkerPlugin } from '@univerjs/docs/worker';

univer.registerPlugin(UniverDocsWorkerPlugin);
```

## 集成说明

- 通过 Univer Facade API 使用本包时，需导入 `@univerjs/docs/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs)
- [GitHub 仓库](https://github.com/dream-num/univer)