# @univerjs/sheets-conditional-formatting

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-conditional-formatting?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-conditional-formatting)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-conditional-formatting?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-conditional-formatting)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-conditional-formatting?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-conditional-formatting)

`@univerjs/sheets-conditional-formatting` 为 Univer Sheets 提供条件格式的核心模型、命令和计算支持。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-conditional-formatting` | `UniverSheetsConditionalFormatting` | 否 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-conditional-formatting
# or
npm install @univerjs/sheets-conditional-formatting
```

## 使用

请先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverSheetsConditionalFormattingPlugin } from '@univerjs/sheets-conditional-formatting';
import EnUS from '@univerjs/sheets-conditional-formatting/locale/en-US';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(EnUS),
    },
});

univer.registerPlugin(UniverSheetsConditionalFormattingPlugin);
```

## 集成说明

当用户需要菜单和规则管理面板时，请将此包与 `@univerjs/sheets-conditional-formatting-ui` 配合使用。
- 通过 Univer Facade API 使用此包时，请导入 `@univerjs/sheets-conditional-formatting/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-conditional-formatting)
- [GitHub 仓库](https://github.com/dream-num/univer)