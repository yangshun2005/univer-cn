# @univerjs/core

[![npm version](https://img.shields.io/npm/v/@univerjs/core?style=flat-square)](https://npmjs.com/package/@univerjs/core)
[![license](https://img.shields.io/npm/l/@univerjs/core?style=flat-square)](https://npmjs.com/package/@univerjs/core)
[![downloads](https://img.shields.io/npm/dm/@univerjs/core?style=flat-square)](https://npmjs.com/package/@univerjs/core)

`@univerjs/core` 是 Univer 的基础。它提供 Univer 运行时、依赖注入、命令与变更服务、数据模型、配置、本地化，以及供上层包使用的共享 Facade 入口。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/core` | `UniverCore` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/core
# or
npm install @univerjs/core
```

## 用法

```ts
import { LocaleType, Univer } from '@univerjs/core';

const univer = new Univer({
    locale: LocaleType.EN_US,
});
```

## 集成说明

- 通过 Univer Facade API 使用本包时，需导入 `@univerjs/core/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/core)
- [GitHub 仓库](https://github.com/dream-num/univer)