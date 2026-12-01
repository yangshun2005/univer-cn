# @univerjs/presets

[![npm version](https://img.shields.io/npm/v/@univerjs/presets?style=flat-square)](https://npmjs.com/package/@univerjs/presets)
[![license](https://img.shields.io/npm/l/@univerjs/presets?style=flat-square)](https://npmjs.com/package/@univerjs/presets)
[![downloads](https://img.shields.io/npm/dm/@univerjs/presets?style=flat-square)](https://npmjs.com/package/@univerjs/presets)

`@univerjs/presets` 提供 `createUniver`，用于组合插件预设并返回带 Facade API 的 Univer 实例。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/presets` | — | 无 | 无 | 无 | 无 |

## 安装

```sh
pnpm add @univerjs/presets
# or
npm install @univerjs/presets
```

## 用法

本示例需安装 `@univerjs/preset-sheets-core`，并提供一个 ID 为 `app` 的 HTML 元素。

```ts
import { UniverSheetsCorePreset } from '@univerjs/preset-sheets-core';
import SheetsCoreEnUS from '@univerjs/preset-sheets-core/locales/en-US';
import { createUniver, LocaleType } from '@univerjs/presets';
import '@univerjs/preset-sheets-core/lib/index.css';

const { univerAPI } = createUniver({
    locale: LocaleType.EN_US,
    locales: { [LocaleType.EN_US]: SheetsCoreEnUS },
    presets: [UniverSheetsCorePreset({ container: 'app' })],
});

univerAPI.createWorkbook({ name: 'Workbook' });
```

## 集成说明

- 安装文档类型所需的预设，并为每种启用的语言合并其语言资源。
- 从所选预设中导入样式。本组合包没有样式表，也没有独立的 Facade/Worker 子路径。
- 每个插件只能通过预设或 `plugins` 选项之一注册，不要同时使用两者注册同一插件。

## 资源

- [文档](https://docs.univer.ai/guides/sheets/getting-started/installation)
- [NPM 包](https://npmjs.com/package/@univerjs/presets)
- [GitHub 仓库](https://github.com/dream-num/univer)