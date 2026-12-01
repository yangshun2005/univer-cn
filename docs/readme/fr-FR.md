<a id="readme-top"></a>

<p align="center"><img src="../../docs/img/readme/hero-banner.png" alt="Univer Office SDK" width="960" /></p>

<h1 align="center">用 Univer Office SDK 构建你自己的 AI 办公套件。</h1>

<p align="center">从开源 Sheets 和 Docs 起步，再接入你自己的应用或智能体。</p>

<p align="center"><a href="#quick-start">🚀 快速开始</a> · <a href="https://github.com/dream-num/univer-workspace">💼 Workspace</a> · <a href="https://docs.univer.ai/">📚 文档</a> · <a href="https://univer.ai/compare/">⚖️ 功能对比</a> · <a href="https://univer.ai/">🌐 官网</a> · <a href="https://docs.univer.ai/showcase">🎮 示例</a> · <a href="https://docs.univer.ai/reference/classes/univer">🔧 API 参考</a> · <a href="https://docs.univer.ai/blog">📝 博客</a></p>

<p align="center"><a href="../../README.md">English</a> · <strong>Français</strong> · <a href="../../docs/readme/de-DE.md">Deutsch</a> · <a href="../../docs/readme/es-ES.md">Español</a> · <a href="../../docs/readme/zh-CN.md">简体中文</a> · <a href="../../docs/readme/zh-TW.md">繁體中文</a> · <a href="../../docs/readme/ja-JP.md">日本語</a> · <a href="../../docs/readme/ko-KR.md">한국어</a></p>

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
  - [开源能力](#open-source-capabilities)
- [🚀 基于开源基础构建](#what-you-can-build)
  - [快速开始：一个开源电子表格编辑器](#quick-start)
  - [将你的应用接入可编辑内容](#connect-your-application-to-editable-content)
- [🏗️ 探索开源架构](#open-source-architecture)
  - [为自定义功能划定清晰边界](#give-custom-features-clear-boundaries)
  - [组合跨功能的修改与撤销/重做](#compose-cross-feature-edits-and-undoredo)
  - [通过 Facade API 和事件连接应用与智能体](#connect-applications-and-agents-through-facade-apis-and-events)
- [🧩 用 Univer Office SDK 扩展你的应用](#open-source-and-commercial-extensions)
  - [范围与许可](#scope-and-licensing)
- [🌐 应用模式与生态](#application-patterns-and-ecosystem)
  - [Univer Workspace：Office SDK 参考应用](#univer-workspace-an-office-sdk-reference-application)
  - [CLI、智能体集成与开发者技能](#cli-agent-integrations-and-developer-skills)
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

**Univer** 是一个办公 SDK，让你在自己的产品中构建 Office 应用。它为现有用户和智能体提供编辑、计算、协作和 Office 文件处理能力，数据与权限由你掌控。产品线覆盖电子表格、文档、演示文稿、关系表、画布和 PDF。

<p align="center"><a href="https://github.com/dream-num/univer-workspace"><img src="../../docs/img/readme/workspace-promo.png" alt="Univer Workspace：开源、开箱即用、可扩展，基于 Univer Office SDK 构建。请在 GitHub 上点亮星标支持项目。" width="720" /></a></p>

Univer Office SDK 包含三部分：

- **Web SDK** 是基础：内容模型、编辑、渲染、公式计算和 Facade API（面向应用的 API）。将其插件组装成嵌入式编辑器或你自己的 Office 应用，也可复用内容模型、命令和计算，在无交互编辑器的情况下做 Headless 处理。
- **Server SDK** 增加后端服务：实时协作、修改历史、Office 文件导入导出。
- **AI SDK** 将 Office 能力接入现有智能体和工作流，提供内容工具以及执行与审阅集成。

**本仓库以 Apache-2.0 提供核心架构和 Web SDK 引擎实现**：内容模型与快照格式、插件与依赖管理、命令系统、公式与渲染引擎、Facade API、UI 基础设施，以及 Sheets 和 Docs 的编辑能力。Web SDK 商业插件、Server SDK 和 AI SDK 商业扩展单独分发并单独授权。

智能体可以使用同样的开源 API；模型和工具编排由你的应用提供。[报价示例](#connect-your-application-to-editable-content)展示了如何在不依赖 AI SDK 的情况下修改、计算和保存。

<a id="open-source-capabilities"></a>

### 开源能力

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th>领域</th>
<th>功能选摘</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Sheets · 编辑与布局</strong></td>
<td>单元格样式、合并单元格、单元格内富文本、冻结窗格、浮动图片、撤销/重做。</td>
</tr>
<tr>
<td><strong>Sheets · 数据与计算</strong></td>
<td>公式、定义名称、筛选、排序、数据验证、条件格式、超链接、批注、查找/替换。</td>
</tr>
<tr>
<td><strong>Docs</strong></td>
<td>富文本编辑、段落格式、列表、超链接、批注、绘图集成。</td>
</tr>
</tbody>
</table>

</div>

功能通过插件和 preset 组装；[快速开始](#quick-start)只使用 **Sheets Core preset**。图片需要相应的绘图插件。开源与商业能力的详细对比见[功能对比](https://univer.ai/compare/)。

以下演示展示 **Univer Office SDK** 更完整的能力集，包含商业能力。它们超出默认开源配置；范围说明见[开源与商业扩展](#open-source-and-commercial-extensions)。

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<tbody>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/spreadsheets"><img src="../../docs/img/readme/cards/sheets.webp" alt="Sheets — 编辑与布局 · 数据与计算 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/docs"><img src="../../docs/img/readme/cards/docs.webp" alt="Docs — 富文本编辑 — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/web-app"><img src="../../docs/img/readme/cards/web-app.webp" alt="Web App — 由电子表格驱动的应用 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/universe"><img src="../../docs/img/readme/cards/universe.webp" alt="Univer — 组合式 Office 内容 — 打开演示" width="420" /></a></td>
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

<p align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/%E2%86%91%20Retour%20en%20haut-30363D?style=flat-square" alt="返回顶部" height="20" /></a></p>

<a id="what-you-can-build"></a>

## 🚀 基于开源基础构建

<p align="center"><img src="../../docs/img/readme/build-banner.png" alt="Build on open source" width="960" /></p>

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th>你的目标</th>
<th>使用开源基础</th>
<th>从哪里开始</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>嵌入 Sheets 或 Docs</strong></td>
<td>为你的应用或智能体产品加入可编辑的 Office 界面，通过 Facade API 接入你的数据。</td>
<td><a href="#quick-start">快速开始</a></td>
</tr>
<tr>
<td><strong>无编辑器处理内容</strong></td>
<td>在 Node.js 中复用内容插件、模型、命令和计算，用于编辑、快照和自动化任务。</td>
<td><a href="https://docs.univer.ai/guides/sheets/getting-started/node">Headless 指南</a></td>
</tr>
<tr>
<td><strong>开发自定义功能或编辑器</strong></td>
<td>复用引擎、UI 组件、插件边界、依赖注入以及命令与撤销系统。基于现有功能扩展 Sheets 和 Docs，或开发你自己的编辑器。</td>
<td><a href="#open-source-architecture">开源架构</a></td>
</tr>
</tbody>
</table>

</div>

**协调跨功能的修改与撤销/重做。** 在筛选范围内插入行会同时修改基础内容和筛选范围；撤销必须同时还原两者。每个功能提供自己的修改和撤销数据，命令负责组合它们的执行与历史。架构介绍说明了如何扩展这些编辑工作流。

<a id="quick-start"></a>

### 快速开始：一个开源电子表格编辑器

在使用 Vite 等打包工具的浏览器应用中：

```bash
pnpm add @univerjs/presets @univerjs/preset-sheets-core
```

初始化 Univer 前先创建容器：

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

页面现在已有一个电子表格编辑器。用返回的 `univerAPI` 对象操作其内容。此示例只使用开源包，无需 Univer 商业许可或 Server SDK。

使用组件化框架时，保留 `createUniver` 返回的 `univer` 实例，并在组件卸载时调用 `univer.dispose()`。参见[生命周期指南](https://docs.univer.ai/guides/sheets/getting-started/lifecycle)。

Preset 负责组装插件并注册其 Facade API。如需手动控制，参见下方 [Plugin Mode 示例](#manual-plugin-composition)。[安装指南](https://docs.univer.ai/guides/sheets/getting-started/installation)涵盖两种模式、peer 依赖和框架集成。

请保持 `@univerjs/*` 协调包版本一致。商业包必须使用对应的版本系列；独立发布的包（如图标）遵循其声明的兼容性。参见 [API 稳定性策略](../../docs/API_STABILITY.md)。

<a id="connect-your-application-to-editable-content"></a>

### 将你的应用接入可编辑内容

Facade API 是应用与工作簿、工作表和区域交互的接口。继续快速开始，填充报价单、从应用代码修改数量并读取重算后的总计：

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

const workbook = un
```