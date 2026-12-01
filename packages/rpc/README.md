# @univerjs/rpc

[![npm version](https://img.shields.io/npm/v/@univerjs/rpc?style=flat-square)](https://npmjs.com/package/@univerjs/rpc)
[![license](https://img.shields.io/npm/l/@univerjs/rpc?style=flat-square)](https://npmjs.com/package/@univerjs/rpc)
[![downloads](https://img.shields.io/npm/dm/@univerjs/rpc?style=flat-square)](https://npmjs.com/package/@univerjs/rpc)

`@univerjs/rpc` 提供浏览器友好的 RPC 层，用于在主线程与 Worker 或其他基于消息的运行时之间通信。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/rpc` | `UniverRpc` | 否 | 否 | 否 | 是 |

## 安装

```sh
pnpm add @univerjs/rpc
# or
npm install @univerjs/rpc
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设配置已完成。

```ts
import { UniverRPCMainThreadPlugin } from '@univerjs/rpc';

const worker = new Worker(new URL('./worker.js', import.meta.url), { type: 'module' });
univer.registerPlugin(UniverRPCMainThreadPlugin, { workerURL: worker });
univer.onDispose(() => worker.terminate());
```

主线程插件类：

- `UniverRPCMainThreadPlugin`

### Worker 用法

在主线程中，从 `@univerjs/rpc` 导入 `UniverRPCMainThreadPlugin`。将 `workerURL` 设为 Worker 的 URL 或实例。

在 Worker 入口中，从 `@univerjs/rpc/worker` 导入 `UniverRPCWorkerThreadPlugin`：

```ts
import { UniverRPCWorkerThreadPlugin } from '@univerjs/rpc/worker';

univer.registerPlugin(UniverRPCWorkerThreadPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/rpc)
- [GitHub 仓库](https://github.com/dream-num/univer)