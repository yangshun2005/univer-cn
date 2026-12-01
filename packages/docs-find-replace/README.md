# @univerjs/docs-find-replace

[![npm version](https://img.shields.io/npm/v/@univerjs/docs-find-replace?style=flat-square)](https://npmjs.com/package/@univerjs/docs-find-replace)
[![license](https://img.shields.io/npm/l/@univerjs/docs-find-replace?style=flat-square)](https://npmjs.com/package/@univerjs/docs-find-replace)
[![downloads](https://img.shields.io/npm/dm/@univerjs/docs-find-replace?style=flat-square)](https://npmjs.com/package/@univerjs/docs-find-replace)

`@univerjs/docs-find-replace` 将共享的查找替换 UI 集成到 Univer Docs。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/docs-find-replace` | `UniverDocsFindReplace` | 无 | 无 | 无 | 无 |

## 安装

```sh
pnpm add @univerjs/docs-find-replace @univerjs/find-replace
# or
npm install @univerjs/docs-find-replace @univerjs/find-replace
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假设该配置已完成。

```ts
import { LocaleType, mergeLocales, Univer } from '@univerjs/core';
import { UniverDocsFindReplacePlugin } from '@univerjs/docs-find-replace';
import { UniverFindReplacePlugin } from '@univerjs/find-replace';
import FindReplaceEnUS from '@univerjs/find-replace/locale/en-US';
import '@univerjs/find-replace/lib/index.css';

const univer = new Univer({
    locale: LocaleType.EN_US,
    locales: {
        [LocaleType.EN_US]: mergeLocales(FindReplaceEnUS),
    },
});

univer.registerPlugin(UniverFindReplacePlugin);
univer.registerPlugin(UniverDocsFindReplacePlugin);
```

## 集成说明

先注册共享的查找替换插件，再注册 Docs 适配器，以便前者提供通用 UI、语言字符串和服务。添加这两个插件前，先配置好 Docs 插件栈的其余部分。

第一阶段仅搜索和替换当前文档正文中的字面文本（含表格），不包括页眉、页脚、批注、绘图、正则表达式、格式搜索、特殊字符、结果侧边栏、预设和 Facade API。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/docs-find-replace)
- [GitHub 仓库](https://github.com/dream-num/univer)