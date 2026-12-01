# @univerjs/ui

[![npm version](https://img.shields.io/npm/v/@univerjs/ui?style=flat-square)](https://npmjs.com/package/@univerjs/ui)
[![license](https://img.shields.io/npm/l/@univerjs/ui?style=flat-square)](https://npmjs.com/package/@univerjs/ui)
[![downloads](https://img.shields.io/npm/dm/@univerjs/ui?style=flat-square)](https://npmjs.com/package/@univerjs/ui)

`@univerjs/ui` 提供 Univer 的共享应用 UI 框架、工作台服务、菜单基础设施、对话框、剪贴板服务和 Facade UI API。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/ui` | `UniverUi` | 是 | 是 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/ui
# 或
npm install @univerjs/ui
```

## 用法

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/ui/lib/index.css';
import EnUS from '@univerjs/ui/locale/en-US';
import { UniverUIPlugin } from '@univerjs/ui';

univer.registerPlugin(UniverUIPlugin);

// 当此包提供 UI 文本时，将 EnUS 合并到你的 Univer 多语言映射中。
```

导出的插件类：

- `UniverUIPlugin`
- `UniverMobileUIPlugin`

## 集成说明

- 通过 Univer Facade API 使用此包时，导入 `@univerjs/ui/facade`。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/ui)
- [GitHub 仓库](https://github.com/dream-num/univer)