# @univerjs/sheets-filter-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-filter-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-filter-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-filter-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-filter-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-filter-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-filter-ui)

`@univerjs/sheets-filter-ui` 为 Univer Sheets 提供筛选菜单、面板和交互 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-filter-ui` | `UniverSheetsFilterUi` | 是 | 是 | 否 | 是 |

## 安装

```sh
pnpm add @univerjs/sheets-filter-ui
# or
npm install @univerjs/sheets-filter-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import '@univerjs/sheets-filter-ui/lib/index.css';
import EnUS from '@univerjs/sheets-filter-ui/locale/en-US';
import { UniverSheetsFilterUIPlugin } from '@univerjs/sheets-filter-ui';

univer.registerPlugin(UniverSheetsFilterUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

主线程插件类：

- `UniverSheetsFilterUIPlugin`
- `UniverSheetsFilterMobileUIPlugin`

### Worker 用法

在主线程中，从 `@univerjs/sheets-filter-ui` 导入 `UniverSheetsFilterUIPlugin`。

在 Worker 入口中，从 `@univerjs/sheets-filter-ui/worker` 导入 `UniverSheetsFilterUIWorkerPlugin`：

```ts
import { UniverSheetsFilterUIWorkerPlugin } from '@univerjs/sheets-filter-ui/worker';

univer.registerPlugin(UniverSheetsFilterUIWorkerPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-filter-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)