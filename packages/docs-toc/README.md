# @univerjs/docs-toc

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-toc?style=flat-square)](https://npmjs.com/package/@univerjs/docs-toc)
[![license](https://img.shields.io/npm/l/@univerjs/docs-toc?style=flat-square)](https://npmjs.com/package/@univerjs/docs-toc)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-toc?style=flat-square)](https://npmjs.com/package/@univerjs/docs-toc)

`@univerjs/docs-toc` 为 Univer Docs 提供目录的插入、更新、删除以及 FIELD 范围查找功能。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-toc` | `UniverDocsToc` | 否 | 否 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/docs-toc
# 或
npm install @univerjs/docs-toc
```

## 用法

请先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。下面的代码片段假设该配置已完成。

```ts
import { UniverDocsTocPlugin } from '@univerjs/docs-toc';

univer.registerPlugin(UniverDocsTocPlugin);
```

当用户需要 Ribbon、右键菜单、对话框和活动范围反馈时，请将此包与 `@univerjs/docs-toc-ui` 配合使用。

更新器目前仅解析基于大纲的目录指令（`\\o`）。其他 Word 目录开关会保留在 FIELD 元数据中，但并非全部会被解析。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-toc)
- [GitHub 仓库](https://github.com/dream-num/univer)