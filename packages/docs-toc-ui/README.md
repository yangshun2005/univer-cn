# @univerjs/docs-toc-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-toc-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-toc-ui)
[![license](https://img.shields.io/npm/l/@univerjs/docs-toc-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-toc-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-toc-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-toc-ui)

`@univerjs/docs-toc-ui` 为 `@univerjs/docs-toc` 提供 Ribbon、右键菜单、更新对话框和活动区域反馈。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-toc-ui` | `UniverDocsTocUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-toc-ui
# or
npm install @univerjs/docs-toc-ui
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言包资源。下面的代码片段假设该配置已完成。

```ts
import '@univerjs/docs-toc-ui/lib/index.css';
import EnUS from '@univerjs/docs-toc-ui/locale/en-US';
import { UniverDocsTocUIPlugin } from '@univerjs/docs-toc-ui';

univer.registerPlugin(UniverDocsTocUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

请在 Docs、Docs UI、Render Engine 和 Docs TOC 核心包之后注册此包。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-toc-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)