# @univerjs/docs-hyper-link

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-hyper-link?style=flat-square)](https://npmjs.com/package/@univerjs/docs-hyper-link)
[![license](https://img.shields.io/npm/l/@univerjs/docs-hyper-link?style=flat-square)](https://npmjs.com/package/@univerjs/docs-hyper-link)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-hyper-link?style=flat-square)](https://npmjs.com/package/@univerjs/docs-hyper-link)

`@univerjs/docs-hyper-link` 提供 Univer Docs 的核心超链接模型和命令。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-hyper-link` | `UniverDocsHyperLink` | 否 | 否 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-hyper-link
# or
npm install @univerjs/docs-hyper-link
```

## 使用

先按[集成配置](https://docs.univer.ai/)完成对应文档类型的设置，包括所需的插件、样式和语言资源。以下代码片段假定该设置已完成。

```ts
import { UniverDocsHyperLinkPlugin } from '@univerjs/docs-hyper-link';

univer.registerPlugin(UniverDocsHyperLinkPlugin);
```

## 集成说明

当用户需要超链接编辑 UI 时，请将此包与 `@univerjs/docs-hyper-link-ui` 配合使用。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-hyper-link)
- [GitHub 仓库](https://github.com/dream-num/univer)