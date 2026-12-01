# @univerjs/sheets-data-validation

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-data-validation?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-data-validation)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-data-validation?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-data-validation)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-data-validation?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-data-validation)

`@univerjs/sheets-data-validation` 将共享的数据验证规则接入 Univer Sheets，并提供表格相关的命令、服务和 Facade API。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-data-validation` | `UniverSheetsDataValidation` | 否 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-data-validation
# or
npm install @univerjs/sheets-data-validation
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码片段假设该配置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverSheetsDataValidationPlugin } from '@univerjs/sheets-data-validation';
import EnUS from '@univerjs/sheets-data-validation/locale/en-US';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(EnUS),
    },
});

univer.registerPlugin(UniverSheetsDataValidationPlugin);
```

## 集成说明

当用户需要验证对话框、下拉框和错误提示 UI 时，请将此包与 `@univerjs/sheets-data-validation-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-data-validation/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-data-validation)
- [GitHub 仓库](https://github.com/dream-num/univer)