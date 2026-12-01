# @univerjs/sheets-conditional-formatting-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-conditional-formatting-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-conditional-formatting-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-conditional-formatting-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-conditional-formatting-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-conditional-formatting-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-conditional-formatting-ui)

`@univerjs/sheets-conditional-formatting-ui` 为 Univer Sheets 提供条件格式面板、菜单和交互 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-conditional-formatting-ui` | `UniverSheetsConditionalFormattingUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-conditional-formatting-ui
# or
npm install @univerjs/sheets-conditional-formatting-ui
```

## 使用

请先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import '@univerjs/sheets-conditional-formatting-ui/lib/index.css';
import EnUS from '@univerjs/sheets-conditional-formatting-ui/locale/en-US';
import { UniverSheetsConditionalFormattingUIPlugin } from '@univerjs/sheets-conditional-formatting-ui';

univer.registerPlugin(UniverSheetsConditionalFormattingUIPlugin);

// 当此包提供 UI 文本时，将 EnUS 合并到你的 Univer 多语言映射中。
```

导出的插件类：

- `UniverSheetsConditionalFormattingUIPlugin`
- `UniverSheetsConditionalFormattingMobileUIPlugin`

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-conditional-formatting-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)