# @univerjs/sheets-thread-comment-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/sheets-thread-comment-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-thread-comment-ui)
[![license](https://img.shields.io/npm/l/@univerjs/sheets-thread-comment-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-thread-comment-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/sheets-thread-comment-ui?style=flat-square)](https://npmjs.com/package/@univerjs/sheets-thread-comment-ui)

`@univerjs/sheets-thread-comment-ui` 为 Univer Sheets 提供线程评论 UI 集成。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/sheets-thread-comment-ui` | `UniverSheetsThreadCommentUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/sheets-thread-comment-ui @univerjs/thread-comment-ui
# or
npm install @univerjs/sheets-thread-comment-ui @univerjs/thread-comment-ui
```

## 使用

先按对应文档类型的[集成配置](https://docs.univer.ai/)完成设置，包括所需插件、样式和多语言资源。下方代码假设该设置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverSheetsThreadCommentUIPlugin } from '@univerjs/sheets-thread-comment-ui';
import SheetsThreadCommentUIEnUS from '@univerjs/sheets-thread-comment-ui/locale/en-US';
import { UniverThreadCommentUIPlugin } from '@univerjs/thread-comment-ui';
import ThreadCommentUIEnUS from '@univerjs/thread-comment-ui/locale/en-US';
import '@univerjs/sheets-thread-comment-ui/lib/index.css';
import '@univerjs/thread-comment-ui/lib/index.css';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(SheetsThreadCommentUIEnUS, ThreadCommentUIEnUS),
    },
});

univer.registerPlugin(UniverThreadCommentUIPlugin);
univer.registerPlugin(UniverSheetsThreadCommentUIPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/sheets-thread-comment-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)