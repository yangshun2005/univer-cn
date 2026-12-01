# @univerjs/preset-sheets-filter

[![npm version](https://img.shields.io/npm/v/@univerjs/preset-sheets-filter?style=flat-square)](https://npmjs.com/package/@univerjs/preset-sheets-filter)
[![license](https://img.shields.io/npm/l/@univerjs/preset-sheets-filter?style=flat-square)](https://npmjs.com/package/@univerjs/preset-sheets-filter)
[![downloads](https://img.shields.io/npm/dm/@univerjs/preset-sheets-filter?style=flat-square)](https://npmjs.com/package/@univerjs/preset-sheets-filter)

`@univerjs/preset-sheets-filter` 提供 Univer Sheets 筛选功能的预设。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/preset-sheets-filter` | — | 是 | 是 | 否 | 是 |

## 安装

```sh
pnpm add @univerjs/preset-sheets-filter
# 或
npm install @univerjs/preset-sheets-filter
```

## 使用

```ts
import { UniverSheetsFilterPreset } from '@univerjs/preset-sheets-filter';

// 配合 createUniver 使用：
// createUniver({ presets: [UniverSheetsFilterPreset()] });
```

### Worker 用法

在主线程中，从 `@univerjs/preset-sheets-filter` 导入 `UniverSheetsFilterPreset`。在 `UniverSheetsCorePreset` 上配置 `workerURL`。

在 Worker 入口中，从 `@univerjs/preset-sheets-filter/worker` 导入 `UniverSheetsFilterWorkerPreset`：

```ts
import { UniverSheetsCoreWorkerPreset } from '@univerjs/preset-sheets-core/worker';
import { UniverSheetsFilterWorkerPreset } from '@univerjs/preset-sheets-filter/worker';
import { createUniver } from '@univerjs/presets';

createUniver({ presets: [UniverSheetsCoreWorkerPreset(), UniverSheetsFilterWorkerPreset()] });
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/preset-sheets-filter)
- [GitHub 仓库](https://github.com/dream-num/univer)