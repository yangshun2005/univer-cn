# @univerjs/action-recorder

[![npm version](https://img.shields.io/npm/v/@univerjs/action-recorder?style=flat-square)](https://npmjs.com/package/@univerjs/action-recorder)
[![license](https://img.shields.io/npm/l/@univerjs/action-recorder?style=flat-square)](https://npmjs.com/package/@univerjs/action-recorder)
[![downloads](https://img.shields.io/npm/dm/@univerjs/action-recorder?style=flat-square)](https://npmjs.com/package/@univerjs/action-recorder)

`@univerjs/action-recorder` 记录 Univer 中的用户操作，并可回放这些操作，用于调试、演示或自动化工作流复现。

## 包概览

| 包 | UMD 全局变量 | CSS | 多语言 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/action-recorder` | `UniverActionRecorder` | 是 | 是 | 否 | 否 |

## 安装

```sh
pnpm add @univerjs/action-recorder
# or
npm install @univerjs/action-recorder
```

## 使用

先按对应文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和多语言资源。以下代码片段假设该配置已完成。

```ts
import '@univerjs/action-recorder/lib/index.css';
import EnUS from '@univerjs/action-recorder/locale/en-US';
import { UniverActionRecorderPlugin } from '@univerjs/action-recorder';

univer.registerPlugin(UniverActionRecorderPlugin);

// Merge EnUS into your Univer locale map when this package contributes UI text.
```

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/action-recorder)
- [GitHub 仓库](https://github.com/dream-num/univer)