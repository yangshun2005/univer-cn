# @univerjs/preset-sheets-core

[![npm version](https://img.shields.io/npm/v/@univerjs/preset-sheets-core?style=flat-square)](https://npmjs.com/package/@univerjs/preset-sheets-core)
[![license](https://img.shields.io/npm/l/@univerjs/preset-sheets-core?style=flat-square)](https://npmjs.com/package/@univerjs/preset-sheets-core)
[![downloads](https://img.shields.io/npm/dm/@univerjs/preset-sheets-core?style=flat-square)](https://npmjs.com/package/@univerjs/preset-sheets-core)

`@univerjs/preset-sheets-core` 提供 Univer Sheets 电子表格核心功能的预设。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/preset-sheets-core` | — | 是 | 是 | 否 | 是 |

## 安装

```sh
pnpm add @univerjs/preset-sheets-core
# or
npm install @univerjs/preset-sheets-core
```

## 使用

```ts
import { UniverSheetsCorePreset } from '@univerjs/preset-sheets-core';

// Use with createUniver:
// createUniver({ presets: [UniverSheetsCorePreset()] });
```

### Worker 用法

在主线程中，从 `@univerjs/preset-sheets-core` 导入 `UniverSheetsCorePreset`。将 `workerURL` 设为 Worker 的 URL 或实例。

在 Worker 入口中，从 `@univerjs/preset-sheets-core/worker` 导入 `UniverSheetsCoreWorkerPreset`：

```ts
import { UniverSheetsCoreWorkerPreset } from '@univerjs/preset-sheets-core/worker';
import { createUniver } from '@univerjs/presets';

createUniver({ presets: [UniverSheetsCoreWorkerPreset()] });
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/preset-sheets-core)
- [GitHub 仓库](https://github.com/dream-num/univer)