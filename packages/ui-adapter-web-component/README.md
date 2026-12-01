# @univerjs/ui-adapter-web-component

[![npm version](https://img.shields.io/npm/v/@univerjs/ui-adapter-web-component?style=flat-square)](https://npmjs.com/package/@univerjs/ui-adapter-web-component)
[![license](https://img.shields.io/npm/l/@univerjs/ui-adapter-web-component?style=flat-square)](https://npmjs.com/package/@univerjs/ui-adapter-web-component)
[![downloads](https://img.shields.io/npm/dm/@univerjs/ui-adapter-web-component?style=flat-square)](https://npmjs.com/package/@univerjs/ui-adapter-web-component)

`@univerjs/ui-adapter-web-component` 将 Univer UI 服务适配到 Web Component 集成。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言包 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/ui-adapter-web-component` | `UniverUiAdapterWebComponent` | 否 | 否 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/ui-adapter-web-component
# or
npm install @univerjs/ui-adapter-web-component
```

## 用法

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码片段假设该配置已完成。

```ts
import { UniverWebComponentAdapterPlugin } from '@univerjs/ui-adapter-web-component';

univer.registerPlugin(UniverWebComponentAdapterPlugin);
```

通过 `web-component` 框架选项注册自定义元素。运行时 Props 会作为 DOM 属性赋给创建的元素，因此支持 `data`、`extraProps` 等对象值。

```ts
class MyPopup extends HTMLElement {
    set data(value: { label?: string } | undefined) {
        this.textContent = value?.label ?? '';
    }
}

univerAPI.registerComponent('my-popup', MyPopup, { framework: 'web-component' });
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/ui-adapter-web-component)
- [GitHub 仓库](https://github.com/dream-num/univer)