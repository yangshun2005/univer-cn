# @univerjs/ui-adapter-vue3

[![npm version](https://img.shields.io/npm/v/@univerjs/ui-adapter-vue3?style=flat-square)](https://npmjs.com/package/@univerjs/ui-adapter-vue3)
[![license](https://img.shields.io/npm/l/@univerjs/ui-adapter-vue3?style=flat-square)](https://npmjs.com/package/@univerjs/ui-adapter-vue3)
[![downloads](https://img.shields.io/npm/dm/@univerjs/ui-adapter-vue3?style=flat-square)](https://npmjs.com/package/@univerjs/ui-adapter-vue3)

`@univerjs/ui-adapter-vue3` 为 Vue 3 集成适配 Univer UI 服务。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/ui-adapter-vue3` | `UniverUiAdapterVue3` | 否 | 否 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/ui-adapter-vue3
# or
npm install @univerjs/ui-adapter-vue3
```

## 使用

先按你的文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假定配置已完成。

```ts
import { UniverVue3AdapterPlugin } from '@univerjs/ui-adapter-vue3';

univer.registerPlugin(UniverVue3AdapterPlugin);
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/ui-adapter-vue3)
- [GitHub 仓库](https://github.com/dream-num/univer)