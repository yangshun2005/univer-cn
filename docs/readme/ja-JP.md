<a id="readme-top"></a>

<p align="center"><img src="../../docs/img/readme/hero-banner.png" alt="Univer Office SDK" width="960" /></p>

<h1 align="center">用 Univer Office SDK 构建你自己的 AI 办公应用。</h1>

<p align="center">从开源的 Sheets 和 Docs 起步，接入你自己的应用或智能体。</p>

<p align="center"><a href="#quick-start">🚀 快速开始</a> · <a href="https://github.com/dream-num/univer-workspace">💼 Workspace</a> · <a href="https://docs.univer.ai/">📚 文档</a> · <a href="https://univer.ai/compare/">⚖️ 功能对比</a> · <a href="https://univer.ai/">🌐 官网</a> · <a href="https://docs.univer.ai/showcase">🎮 案例展示</a> · <a href="https://docs.univer.ai/reference/classes/univer">🔧 API Reference</a> · <a href="https://docs.univer.ai/blog">📝 博客</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="../../docs/readme/fr-FR.md">Français</a> · <a href="../../docs/readme/de-DE.md">Deutsch</a> · <a href="../../docs/readme/es-ES.md">Español</a> · <a href="../../docs/readme/zh-CN.md">简体中文</a> · <a href="../../docs/readme/zh-TW.md">繁體中文</a> · <strong>日本語</strong> · <a href="../../docs/readme/ko-KR.md">한국어</a></p>

<p align="center">
  <a href="https://github.com/dream-num/univer/releases"><img src="https://img.shields.io/github/v/release/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=4F46E5&amp;logo=github&amp;logoColor=white" alt="Release" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/github/license/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=0F766E" alt="License" /></a>
  <a href="https://github.com/dream-num/univer/actions/workflows/build-packages.yml"><img src="https://img.shields.io/github/actions/workflow/status/dream-num/univer/build-packages.yml?style=flat&amp;labelColor=30363D" alt="Build" /></a>
  <a href="https://www.codefactor.io/repository/github/dream-num/univer/overview/dev"><img src="https://www.codefactor.io/repository/github/dream-num/univer/badge/dev?style=flat" alt="CodeFactor" /></a>
  <a href="https://codecov.io/gh/dream-num/univer"><img src="https://img.shields.io/codecov/c/gh/dream-num/univer?token=aPfyW2pIMN&amp;style=flat&amp;labelColor=30363D" alt="Codecov" /></a>
</p>

<p align="center">
  <a href="https://github.com/dream-num/univer"><img src="https://img.shields.io/github/stars/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=4F46E5" alt="Stars" /></a>
  <a href="https://github.com/dream-num/univer/graphs/contributors"><img src="https://img.shields.io/github/contributors/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=4F46E5" alt="Contributors" /></a>
  <a href="https://github.com/dream-num/univer/issues"><img src="https://img.shields.io/github/issues/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=4F46E5" alt="Issues" /></a>
  <a href="https://github.com/dream-num/univer/commits/dev/"><img src="https://img.shields.io/github/last-commit/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=4F46E5" alt="Last Commit" /></a>
</p>

<p align="center">
  <a href="https://discord.gg/z3NKNT6D2f"><img src="https://img.shields.io/discord/1136129819961217077?logo=discord&amp;logoColor=FFFFFF&amp;label=discord&amp;color=5865F2&amp;style=flat&amp;labelColor=30363D" alt="Discord" /></a>
  <a href="https://twitter.com/univerhq"><img src="https://img.shields.io/badge/%40univerhq-18181B?style=flat&amp;logo=x&amp;logoColor=white" alt="X: @univerhq" /></a>
  <a href="https://opencollective.com/univer"><img src="https://img.shields.io/opencollective/all/univer?logo=opencollective&amp;style=flat&amp;labelColor=30363D&amp;color=0F766E&amp;label=supporters&amp;logoColor=white" alt="Open Collective" /></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/4376"><img src="https://trendshift.io/api/badge/repositories/4376" alt="Trendshift" /></a>
</p>

<details>
<summary>目录</summary>

- [💡 Univer 是什么？](#what-is-univer)
  - [开源功能](#open-source-capabilities)
- [🚀 基于开源基础构建](#what-you-can-build)
  - [快速开始：开源电子表格编辑器](#quick-start)
  - [将应用接入可编辑内容](#connect-your-application-to-editable-content)
- [🏗️ 了解开源架构](#open-source-architecture)
  - [为自定义功能划定清晰边界](#give-custom-features-clear-boundaries)
  - [组合跨功能编辑与撤销／重做](#compose-cross-feature-edits-and-undoredo)
  - [通过 Facade API 和事件连接应用与智能体](#connect-applications-and-agents-through-facade-apis-and-events)
- [🧩 用 Univer Office SDK 扩展应用](#open-source-and-commercial-extensions)
  - [范围与许可](#scope-and-licensing)
- [🌐 应用模式与生态](#application-patterns-and-ecosystem)
  - [Univer Workspace：Office SDK 参考应用](#univer-workspace-an-office-sdk-reference-application)
  - [CLI、智能体集成与开发技能](#cli-agent-integrations-and-developer-skills)
- [📚 文档与贡献](#documentation-and-contributing)
  - [运行时兼容性](#runtime-compatibility)
- [💬 社区](#community)
- [🔒 安全](#security)
- [❤️ 赞助者](#sponsors)
- [📄 许可证](#license)

</details>

<a id="what-is-univer"></a>

## 💡 Univer 是什么？

<p align="center"><img src="../../docs/img/readme/intro-banner.png" alt="Univer Office SDK: Web, Server, and AI SDKs" width="960" /></p>

**Univer** 是一个用于在自有产品中构建办公应用的 Office SDK。它使用你自己的数据和权限，为用户或现有智能体提供办公编辑、计算、协作和文件处理能力。产品覆盖电子表格、文档、演示文稿、关系表、画布和 PDF。

<p align="center"><a href="https://github.com/dream-num/univer-workspace"><img src="../../docs/img/readme/workspace-promo.png" alt="Univer Workspace：开箱即用、可扩展的开源应用，基于 Univer Office SDK 构建。在 GitHub 上点星支持。" width="720" /></a></p>

Univer Office SDK 由三部分组成。

- **Web SDK** 是基础部分，提供内容模型、编辑、渲染、公式计算和 Facade API（面向应用的 API）。你可以组合插件构建嵌入式编辑器或自有办公应用，也可以不启动交互式编辑器，以 Headless 方式复用内容模型、命令和计算。
- **Server SDK** 增加后端服务，支持实时协作、编辑历史和办公文件导入导出。
- **AI SDK** 通过内容工具、执行和评审的集成，将办公能力接入现有智能体或工作流。

**本仓库以 Apache-2.0 提供 Web SDK 的核心架构和引擎实现**，包括内容模型与快照格式、插件与依赖管理、命令系统、公式与渲染引擎、Facade API、UI 基础，以及 Sheets 和 Docs 的编辑功能。商用 Web SDK 插件、Server SDK 和商用 AI SDK 扩展单独分发并单独授权。

智能体也可以使用同一套开源 API。模型与工具的编排由应用侧负责。[报价单示例](#connect-your-application-to-editable-content)不依赖 AI SDK，即可完成编辑、计算和保存。

<a id="open-source-capabilities"></a>

### 开源功能

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th>领域</th>
<th>主要功能</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Sheets · 编辑与布局</strong></td>
<td>单元格样式、合并单元格、单元格内富文本、冻结窗格、浮动图片、撤销／重做。</td>
</tr>
<tr>
<td><strong>Sheets · 数据与计算</strong></td>
<td>公式、定义名称、筛选、排序、数据验证、条件格式、超链接、批注、查找与替换。</td>
</tr>
<tr>
<td><strong>Docs</strong></td>
<td>富文本编辑、段落格式、列表、超链接、批注、绘图功能集成。</td>
</tr>
</tbody>
</table>

</div>

功能通过组合插件和预设来配置。[快速开始](#quick-start)只使用 **Sheets Core 预设**。图片需要对应的绘图插件。开源与商用功能的详细范围请参阅[功能对比](https://univer.ai/compare/)。

以下演示展示包含商用功能的完整 **Univer Office SDK**，功能多于标准开源配置。范围请参阅[开源与商用扩展](#open-source-and-commercial-extensions)。

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<tbody>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/spreadsheets"><img src="../../docs/img/readme/cards/sheets.webp" alt="Sheets — 编辑与布局 · 数据与计算 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/docs"><img src="../../docs/img/readme/cards/docs.webp" alt="Docs — 富文本编辑 — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/web-app"><img src="../../docs/img/readme/cards/web-app.webp" alt="Web App — 结合表格的应用 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/universe"><img src="../../docs/img/readme/cards/universe.webp" alt="Univer — 组合办公内容 — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/slides"><img src="../../docs/img/readme/cards/slides.webp" alt="Slides — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/relational-tables"><img src="../../docs/img/readme/cards/relational-tables.webp" alt="Relational Tables — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/canvases"><img src="../../docs/img/readme/cards/canvases.webp" alt="Canvases — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/pdf"><img src="../../docs/img/readme/cards/pdf.webp" alt="PDF — 打开演示" width="420" /></a></td>
</tr>
</tbody>
</table>

</div>

<p align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/%E2%86%91%20%E5%85%88%E9%A0%AD%E3%81%AB%E6%88%BB%E3%82%8B-30363D?style=flat-square" alt="返回顶部" height="20" /></a></p>

<a id="what-you-can-build"></a>

## 🚀 基于开源基础构建

<p align="center"><img src="../../docs/img/readme/build-banner.png" alt="Build on open source" width="960" /></p>

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th>目标</th>
<th>如何使用开源基础</th>
<th>开始</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>嵌入 Sheets 或 Docs</strong></td>
<td>在应用或智能体产品中加入可编辑的办公界面，通过 Facade API 接入数据。</td>
<td><a href="#quick-start">快速开始</a></td>
</tr>
<tr>
<td><strong>无编辑器处理内容</strong></td>
<td>在 Node.js 中复用内容插件、模型、命令和计算，执行编辑、快照和自动化任务。</td>
<td><a href="https://docs.univer.ai/guides/sheets/getting-started/node">Headless 指南</a></td>
</tr>
<tr>
<td><strong>开发自有功能或编辑器</strong></td>
<td>复用引擎、UI 组件、插件边界、依赖注入和命令／撤销系统。可参考现有功能扩展 Sheets 和 Docs，或开发自有编辑器。</td>
<td><a href="#open-source-architecture">开源架构</a></td>
</tr>
</tbody>
</table>

</div>

**让跨功能的编辑与撤销／重做保持联动。** 在筛选范围内插入行时，底层内容和筛选范围都会变化，撤销时必须同时恢复两者。各功能提供变更和撤销数据，命令负责汇总执行与历史。架构说明将介绍如何扩展这类编辑流程。

<a id="quick-start"></a>

### 快速开始：开源电子表格编辑器

在 Vite 等打包器构建的浏览器应用中执行：

```bash
pnpm add @univerjs/presets @univerjs/preset-sheets-core
```

初始化 Univer 前先创建容器。

```html
<div id="app" style="height: 100vh"></div>
```

```ts
import { UniverSheetsCorePreset } from '@univerjs/preset-sheets-core'
import UniverPresetSheetsCoreEnUS from '@univerjs/preset-sheets-core/locales/en-US'
import { createUniver, LocaleType, mergeLocales } from '@univerjs/presets'
import '@univerjs/preset-sheets-core/lib/index.css'

const { univerAPI } = createUniver({
  locale: LocaleType.EN_US,
  locales: {
    [LocaleType.EN_US]: mergeLocales(UniverPresetSheetsCoreEnUS),
  },
  presets: [
    UniverSheetsCorePreset({
      container: 'app',
    }),
  ],
})

univerAPI.createWorkbook({})
```

页面现在会显示电子表格编辑器。可通过返回的 `univerAPI` 操作内容。此示例使用开源包，无需商用 Univer 许可证或 Server SDK。

在组件框架中，请保留 `createUniver` 返回的 `univer` 实例，并在组件卸载时调用 `univer.dispose()`。请参阅[生命周期指南](https://docs.univer.ai/guides/sheets/getting-started/lifecycle)。

预设会组合插件并注册 Facade API。如需手动控制，请参阅下方的[插件模式示例](#manual-plugin-composition)。[安装指南](https://docs.univer.ai/guides/sheets/getting-started/installation)涵盖两种模式、对等依赖和框架集成。

相互配合的 `@univerjs/*` 包应保持同一版本。商用包使用对应的发布系列。图标等独立发布的包遵循各自声明的兼容性。请参阅 [API 稳定性策略](../../docs/API_STABILITY.md)。

<a id="connect-your-application-to-editable-content"></a>

### 将应用接入可编辑内容

Facade API 是面向应用的接口，用于操作工作簿、工作表和区域。接着快速开始，填入报价单，从应用代码更新数量，并读取重新计算后的合计。

```ts
// Wait for formula controllers before editing a newly created workbook.
await new Promise<void>((resolve) => {
  if (univerAPI.getCurrentLifecycleStage() >= univerAPI.Enum.LifecycleStages.Steady) {
    resolve()
    return
  }
  const listener = univerAPI.addEvent(univerAPI.Event.LifeCycleChanged, ({ stage }) => {
    if (stage === univerAPI.Enum.LifecycleStages.Steady) {
      listener.dispose()
      resolve()
    }
  })
})

const
```