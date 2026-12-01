# @univerjs/design

[![npm version](https://img.shields.io/npm/v/@univerjs/design?style=flat-square)](https://npmjs.com/package/@univerjs/design)
[![license](https://img.shields.io/npm/l/@univerjs/design?style=flat-square)](https://npmjs.com/package/@univerjs/design)
[![downloads](https://img.shields.io/npm/dm/@univerjs/design?style=flat-square)](https://npmjs.com/package/@univerjs/design)

`@univerjs/design` 包含 Univer UI 包共用的 React 设计组件、token、样式和语言资源。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言资源 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/design` | `UniverDesign` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/design
# or
npm install @univerjs/design
```

## 用法

```ts
import '@univerjs/design/lib/index.css';
import DesignEnUS from '@univerjs/design/locale/en-US';
```

## 集成说明

React 16.9 至 17 需将打包器的 `react-dom/client` 别名指向 `@univerjs/design/compat/react-dom-client.cjs`。React 16.9 至 16.13 还需将 `react/jsx-runtime` 和 `react/jsx-dev-runtime` 指向 `@univerjs/design/compat/jsx-runtime.cjs`。

通过 script 标签集成时，需在宿主提供 `React` 和 `ReactDOM` 全局变量之后、加载 Univer UMD 包之前，加载 `@univerjs/design/compat/react-umd.js`。React 19 宿主还必须在 `ReactDOM` 上暴露其 `react-dom/client` 渲染器。

水合服务端渲染的组件时，需为字段、字段组、折叠面板、面板分区、工具提示和命令菜单（包括其分组和条目）传入匹配的显式 ID。为单选组传入匹配的 `name`。

固定使用历史版本 `@types/react@16.9` 声明的 TypeScript 项目，可在应用声明文件中添加 `import type {} from '@univerjs/design/compat/react16.d.ts';`。最新 React 16 类型定义已包含这些类型。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/design)
- [GitHub 仓库](https://github.com/dream-num/univer)