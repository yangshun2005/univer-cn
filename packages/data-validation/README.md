# @univerjs/data-validation

[![npm version](https://img.shields.io/npm/v/@univerjs/data-validation?style=flat-square)](https://npmjs.com/package/@univerjs/data-validation)
[![license](https://img.shields.io/npm/l/@univerjs/data-validation?style=flat-square)](https://npmjs.com/package/@univerjs/data-validation)
[![downloads](https://img.shields.io/npm/dm/@univerjs/data-validation?style=flat-square)](https://npmjs.com/package/@univerjs/data-validation)

`@univerjs/data-validation` 提供表格数据验证功能共用的数据验证模型和规则服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/data-validation` | `UniverDataValidation` | 否 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/data-validation
# or
npm install @univerjs/data-validation
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假设集成配置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverDataValidationPlugin } from '@univerjs/data-validation';
import DataValidationEnUS from '@univerjs/data-validation/locale/en-US';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(DataValidationEnUS),
    },
});

univer.registerPlugin(UniverDataValidationPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/data-validation)
- [GitHub 仓库](https://github.com/dream-num/univer)