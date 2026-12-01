# @univerjs/telemetry

[![npm version](https://img.shields.io/npm/v/@univerjs/telemetry?style=flat-square)](https://npmjs.com/package/@univerjs/telemetry)
[![license](https://img.shields.io/npm/l/@univerjs/telemetry?style=flat-square)](https://npmjs.com/package/@univerjs/telemetry)
[![downloads](https://img.shields.io/npm/dm/@univerjs/telemetry?style=flat-square)](https://npmjs.com/package/@univerjs/telemetry)

`@univerjs/telemetry` 定义了 Univer 各包使用的遥测服务接口。应用可实现并注册该服务，以收集使用或诊断事件。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/telemetry` | `UniverTelemetry` | 否 | 否 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/telemetry
# or
npm install @univerjs/telemetry
```

## 使用

```ts
import { ITelemetryService } from '@univerjs/telemetry';
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/telemetry)
- [GitHub 仓库](https://github.com/dream-num/univer)