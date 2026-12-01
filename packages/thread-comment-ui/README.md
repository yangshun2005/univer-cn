# @univerjs/thread-comment-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/thread-comment-ui?style=flat-square)](https://npmjs.com/package/@univerjs/thread-comment-ui)
[![license](https://img.shields.io/npm/l/@univerjs/thread-comment-ui?style=flat-square)](https://npmjs.com/package/@univerjs/thread-comment-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/thread-comment-ui?style=flat-square)](https://npmjs.com/package/@univerjs/thread-comment-ui)

`@univerjs/thread-comment-ui` 提供 Docs 和 Sheets 集成共用的线程评论 UI 组件与服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/thread-comment-ui` | `UniverThreadCommentUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/thread-comment-ui
# or
npm install @univerjs/thread-comment-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import '@univerjs/thread-comment-ui/lib/index.css';
import EnUS from '@univerjs/thread-comment-ui/locale/en-US';
import { UniverThreadCommentUIPlugin } from '@univerjs/thread-comment-ui';

univer.registerPlugin(UniverThreadCommentUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 集成说明

`@univerjs/sheets-thread-comment-ui` 和 `@univerjs/docs-thread-comment-ui` 等产品专用包构建在此共享 UI 层之上。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/thread-comment-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)