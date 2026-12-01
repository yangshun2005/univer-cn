# @univerjs/docs-hyper-link-ui

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-hyper-link-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-hyper-link-ui)
[![license](https://img.shields.io/npm/l/@univerjs/docs-hyper-link-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-hyper-link-ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-hyper-link-ui?style=flat-square)](https://npmjs.com/package/@univerjs/docs-hyper-link-ui)

`@univerjs/docs-hyper-link-ui` 为 Univer Docs 提供创建和编辑超链接的 UI。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-hyper-link-ui` | `UniverDocsHyperLinkUi` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-hyper-link-ui
# or
npm install @univerjs/docs-hyper-link-ui
```

## 使用

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码假设集成配置已完成。

```ts
import '@univerjs/docs-hyper-link-ui/lib/index.css';
import EnUS from '@univerjs/docs-hyper-link-ui/locale/en-US';
import { UniverDocsHyperLinkUIPlugin } from '@univerjs/docs-hyper-link-ui';

univer.registerPlugin(UniverDocsHyperLinkUIPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 集成说明

请在 Docs、Docs UI 和 Docs 超链接核心包之后注册本包。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-hyper-link-ui)
- [GitHub 仓库](https://github.com/dream-num/univer)