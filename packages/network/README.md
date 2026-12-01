# @univerjs/network

[![npm version](https://img.shields.io/npm/v/@univerjs/network?style=flat-square)](https://npmjs.com/package/@univerjs/network)
[![license](https://img.shields.io/npm/l/@univerjs/network?style=flat-square)](https://npmjs.com/package/@univerjs/network)
[![downloads](https://img.shields.io/npm/dm/@univerjs/network?style=flat-square)](https://npmjs.com/package/@univerjs/network)

`@univerjs/network` 为 Univer 运行时提供基础网络服务抽象，尤其面向协作类集成。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言资源 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/network` | `UniverNetwork` | 无 | 无 | 是 | 无 |

## 安装

```sh
pnpm add @univerjs/network
# or
npm install @univerjs/network
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设集成配置已完成。

```ts
import { UniverNetworkPlugin } from '@univerjs/network';

univer.registerPlugin(UniverNetworkPlugin);
```

## 集成说明

- 通过 Univer Facade API 使用本包时，请导入 `@univerjs/network/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/network)
- [GitHub 仓库](https://github.com/dream-num/univer)