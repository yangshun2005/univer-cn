# @univerjs/rpc-node

[![npm version](https://img.shields.io/npm/v/@univerjs/rpc-node?style=flat-square)](https://npmjs.com/package/@univerjs/rpc-node)
[![license](https://img.shields.io/npm/l/@univerjs/rpc-node?style=flat-square)](https://npmjs.com/package/@univerjs/rpc-node)
[![downloads](https://img.shields.io/npm/dm/@univerjs/rpc-node?style=flat-square)](https://npmjs.com/package/@univerjs/rpc-node)

`@univerjs/rpc-node` 提供 Univer RPC 场景的 Node.js 对应实现，让主线程与 worker 侧的插件能在浏览器之外通信。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/rpc-node` | `UniverRpcNode` | 否 | 否 | 否 | 是 |

## 安装

```sh
pnpm add @univerjs/rpc-node
# 或
npm install @univerjs/rpc-node
```

## 用法

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。下面的代码片段假设该配置已完成。

```ts
import { fileURLToPath } from 'node:url';
import { UniverRPCNodeMainPlugin } from '@univerjs/rpc-node';

const workerSrc = fileURLToPath(new URL('./worker.js', import.meta.url));
univer.registerPlugin(UniverRPCNodeMainPlugin, { workerSrc });
```

主线程插件类：

- `UniverRPCNodeMainPlugin`

### Worker 用法

在主线程中，从 `@univerjs/rpc-node` 导入 `UniverRPCNodeMainPlugin`，并将 `workerSrc` 设为 worker 模块路径。

在 worker 入口中，从 `@univerjs/rpc-node/worker` 导入 `UniverRPCNodeWorkerPlugin`：

```ts
import { UniverRPCNodeWorkerPlugin } from '@univerjs/rpc-node/worker';

univer.registerPlugin(UniverRPCNodeWorkerPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/rpc-node)
- [GitHub 仓库](https://github.com/dream-num/univer)