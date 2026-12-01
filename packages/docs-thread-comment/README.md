# @univerjs/docs-thread-comment

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/docs-thread-comment)
[![license](https://img.shields.io/npm/l/@univerjs/docs-thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/docs-thread-comment)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/docs-thread-comment)

`@univerjs/docs-thread-comment` 提供模型命令和 Facade API，用于锚定到固定文档文本范围的评论。它不依赖 UI 或渲染，可在 Node 环境中使用。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-thread-comment` | `UniverDocsThreadComment` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-thread-comment
# or
npm install @univerjs/docs-thread-comment
```

## 用法

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言包资源。以下代码片段假设该配置已完成。

```ts
import { UniverDocsThreadCommentPlugin } from '@univerjs/docs-thread-comment';
import '@univerjs/docs-thread-comment/facade';

univer.registerPlugin(UniverDocsThreadCommentPlugin);

const range = univerAPI.getActiveDocument()?.getTextRange(0, 12);
await range?.createCommentAsync('Verify this introduction.', { id: 'review-intro' });
```

如需菜单、画布装饰或共享侧边栏，请单独使用 `@univerjs/docs-thread-comment-ui`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-thread-comment)
- [GitHub 仓库](https://github.com/dream-num/univer)