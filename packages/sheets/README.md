# @univerjs/sheets

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets?style=flat-square)](https://npmjs.com/package/@univerjs/sheets)
[![license](https://img.shields.io/npm/l/@univerjs/sheets?style=flat-square)](https://npmjs.com/package/@univerjs/sheets)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets?style=flat-square)](https://npmjs.com/package/@univerjs/sheets)

`@univerjs/sheets` 提供 Univer Sheets 的核心电子表格数据模型和业务逻辑，不依赖 UI 层。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets` | `UniverSheets` | 否 | 是 | 是 | 是 |

## 安装

```sh
pnpm add @univerjs/sheets
# 或
npm install @univerjs/sheets
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import EnUS from '@univerjs/sheets/locale/en-US';
import { UniverSheetsPlugin } from '@univerjs/sheets';

univer.registerPlugin(UniverSheetsPlugin);

// 当本包提供 UI 文本时，将 EnUS 合并到你的 Univer 多语言映射中。
```

### Worker 用法

在主线程中，从 `@univerjs/sheets` 导入 `UniverSheetsPlugin`。设置 `notExecuteFormula: true` 将计算委托给 Worker。

在 Worker 入口中，从 `@univerjs/sheets/worker` 导入 `UniverSheetsPlugin`：

```ts
import { UniverSheetsPlugin } from '@univerjs/sheets/worker';

univer.registerPlugin(UniverSheetsPlugin, { onlyRegisterFormulaRelatedMutations: true });
```

## 集成说明

- 通过 Univer Facade API 使用本包时，导入 `@univerjs/sheets/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets)
- [GitHub 仓库](https://github.com/dream-num/univer)