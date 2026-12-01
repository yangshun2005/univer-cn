

> **[中文化] univer**
>
> 此项目是 [dream-num/univer](https://github.com/dream-num/univer) 的中文翻译版本。
> - 原项目 Stars: 32297
> - 主语言: TypeScript
> - 许可证: Apache-2.0
> - 翻译日期: 2026-12-01
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

Univer 是一个 Office SDK，用来在你自己的产品里构建 Office 应用。它提供表格、文档、演示文稿、关系表、画布和 PDF 的编辑、计算、协作与文件处理能力，面向用户和已有 agent，使用你自己的数据和权限。本仓库以 Apache-2.0 开源的是 Web SDK 的核心架构与引擎实现，包括内容模型与快照格式、插件与依赖管理、命令系统、公式与渲染引擎、Facade API、UI 基础，以及 Sheets 和 Docs 的编辑能力。它解决的是「不想从零造一个在线表格/文档编辑器，但需要把 Office 能力嵌进自己产品」这类需求。

### 快速上手（最短路径）

1. 确认本机 Node.js 版本满足 `>=22.18`（来自 package.json 的 `devEngines.runtime`）。
2. 安装 pnpm，版本为 `pnpm@12.21.0`（来自 package.json 的 `packageManager` 字段）。
3. 克隆仓库并进入目录：`git clone https://github.com/dream-num/univer.git`，`cd univer`。
4. 安装依赖：原文未提供明确命令，请参考下方 README 正文（仓库使用 pnpm workspace，存在 `pnpm-lock.yaml` 与 `pnpm-workspace.yaml`）。
5. 启动示例：`pnpm dev`（对应脚本 `pnpm --filter univer-examples dev`）。
6. 构建产物：`pnpm build`（依次执行 `build:plugins` 与 `build:presets`）。

### 环境要求

- 操作系统：原文未说明。
- 硬件：原文未说明。
- 运行时：Node.js `>=22.18`（来自 package.json 的 `devEngines.runtime`）。
- 包管理器：pnpm `12.21.0`（来自 package.json 的 `packageManager`）。
- 主语言：TypeScript；许可证 Apache-2.0。
- 国内网络环境可能需要为 npm/pnpm 更换镜像源或配置加速下载（材料未提及具体镜像地址，此处仅为通用提示）。

### 常见坑与注意事项

- Node 版本有硬性下限 `>=22.18`，低于该版本可能无法正常安装或运行。
- 必须使用 pnpm 且版本为 `12.21.0`，用 npm/yarn 安装可能与 workspace 配置不兼容（依据 `packageManager` 与 `pnpm-workspace.yaml` 判断）。
- 本仓库开源范围仅限 Web SDK 的核心架构与引擎实现；README 提到商业 Web SDK 插件等其余部分，使用前需确认功能是否在开源范围内。
- 原文未说明是否需要 API Key、是否需要下载大文件，也未说明平台限制，这些信息暂无法从材料判断。

---



---

<a id="readme-top"></a>

<p align="center"><img src="./docs/img/readme/hero-banner.png" alt="Univer Office SDK" width="960" /></p>

<h1 align="center">使用 Univer Office SDK 构建你自己的 AI 办公应用。</h1>

<p align="center">从开源表格和文档起步，再接入你自己的应用或智能体。</p>

<p align="center"><a href="#quick-start">🚀 快速开始</a> · <a href="https://github.com/dream-num/univer-workspace">💼 工作区</a> · <a href="https://docs.univer.ai/">📚 文档</a> · <a href="https://univer.ai/compare/">⚖️ 功能对比</a> · <a href="https://univer.ai/">🌐 官网</a> · <a href="https://docs.univer.ai/showcase">🎮 案例展示</a> · <a href="https://docs.univer.ai/reference/classes/univer">🔧 API 参考</a> · <a href="https://docs.univer.ai/blog">📝 博客</a></p>

<p align="center"><strong>English</strong> · <a href="./docs/readme/fr-FR.md">Français</a> · <a href="./docs/readme/de-DE.md">Deutsch</a> · <a href="./docs/readme/es-ES.md">Español</a> · <a href="./docs/readme/zh-CN.md">简体中文</a> · <a href="./docs/readme/zh-TW.md">繁體中文</a> · <a href="./docs/readme/ja-JP.md">日本語</a> · <a href="./docs/readme/ko-KR.md">한국어</a></p>

<p align="center">
  <a href="https://github.com/dream-num/univer/releases"><img src="https://img.shields.io/github/v/release/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=4F46E5&amp;logo=github&amp;logoColor=white" alt="Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/dream-num/univer?style=flat&amp;labelColor=30363D&amp;color=0F766E" alt="License" /></a>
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
  - [快速开始：开源电子表格编辑器](#quick-start)
  - [将应用接入可编辑内容](#connect-your-application-to-editable-content)
- [🏗️ 探索开源架构](#open-source-architecture)
  - [为自定义功能划定清晰边界](#give-custom-features-clear-boundaries)
  - [组合跨功能编辑与撤销/重做](#compose-cross-feature-edits-and-undoredo)
  - [通过 Facade API 和事件连接应用与智能体](#connect-applications-and-agents-through-facade-apis-and-events)
- [🧩 使用 Univer Office SDK 扩展应用](#open-source-and-commercial-extensions)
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

<p align="center"><img src="./docs/img/readme/intro-banner.png" alt="Univer Office SDK：Web、Server 和 AI SDK" width="960" /></p>

**Univer** 是一款 Office SDK，用于在你自己的产品中构建 Office 应用。它基于你的数据和权限，为人和现有智能体提供 Office 编辑、计算、协作和文件处理能力。产品家族覆盖电子表格、文档、演示文稿、关系表、画布和 PDF。

<p align="center"><a href="https://github.com/dream-num/univer-workspace"><img src="./docs/img/readme/workspace-promo.png" alt="Univer Workspace：开源、开箱即用且可扩展，基于 Univer Office SDK 构建。在 GitHub 上点星。" width="720" /></a></p>

Univer Office SDK 包含三部分：

- **Web SDK** 是基础：内容模型、编辑、渲染、公式计算和 Facade API（面向应用的 API）。将其插件组合成嵌入式编辑器或你自己的 Office 应用，并复用内容模型、命令和计算能力，在无交互编辑器的情况下进行 Headless 处理。
- **Server SDK** 增加后端服务，用于实时协作、编辑历史和 Office 文件导入导出。
- **AI SDK** 将 Office 能力接入现有智能体和工作流，提供内容工具、执行和审阅集成。

**本仓库以 Apache-2.0 提供 Web SDK 的核心架构和引擎实现**：内容模型与快照格式、插件与依赖管理、命令系统、公式与渲染引擎、Facade API、UI 基础，以及表格和文档编辑能力。商业 Web SDK 插件、Server SDK 和商业 AI SDK 扩展单独分发和授权。

智能体可以使用相同的开源 API；你的应用负责模型和工具编排。[报价示例](#connect-your-application-to-editable-content)演示了不依赖 AI SDK 的编辑、计算和保存。

<a id="open-source-capabilities"></a>

### 开源能力

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th>领域</th>
<th>部分能力</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>表格 · 编辑与布局</strong></td>
<td>单元格样式、合并单元格、单元格内富文本、冻结窗格、浮动图片、撤销/重做。</td>
</tr>
<tr>
<td><strong>表格 · 数据与计算</strong></td>
<td>公式、定义名称、筛选、排序、数据验证、条件格式、超链接、批注、查找替换。</td>
</tr>
<tr>
<td><strong>文档</strong></td>
<td>富文本编辑、段落格式、列表、超链接、批注、绘图集成。</td>
</tr>
</tbody>
</table>

</div>

功能通过插件和预设组合；[快速开始](#quick-start)仅使用 **Sheets Core 预设**。图片使用对应的绘图插件。详细的开源与商业覆盖范围见[功能对比](https://univer.ai/compare/)。

以下演示展示了更广泛的 **Univer Office SDK**，包括商业能力。它们展示的内容多于默认开源配置；范围说明见[开源与商业扩展](#open-source-and-commercial-extensions)。

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<tbody>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/spreadsheets"><img src="./docs/img/readme/cards/sheets.webp" alt="表格 — 编辑与布局 · 数据与计算 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/docs"><img src="./docs/img/readme/cards/docs.webp" alt="文档 — 富文本编辑 — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/web-app"><img src="./docs/img/readme/cards/web-app.webp" alt="Web 应用 — 由表格驱动的应用 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/universe"><img src="./docs/img/readme/cards/universe.webp" alt="Univer — 组合式 Office 内容 — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/slides"><img src="./docs/img/readme/cards/slides.webp" alt="演示文稿 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/relational-tables"><img src="./docs/img/readme/cards/relational-tables.webp" alt="关系表 — 打开演示" width="420" /></a></td>
</tr>
<tr>
  <td width="50%"><a href="https://univer.ai/demo/canvases"><img src="./docs/img/readme/cards/canvases.webp" alt="画布 — 打开演示" width="420" /></a></td>
  <td width="50%"><a href="https://univer.ai/demo/pdf"><img src="./docs/img/readme/cards/pdf.webp" alt="PDF — 打开演示" width="420" /></a></td>
</tr>
</tbody>
</table>

</div>

<p align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/%E2%86%91%20Back%20to%20top-30363D?style=flat-square" alt="返回顶部" height="20" /></a></p>

<a id="what-you-can-build"></a>

## 🚀 基于开源基础构建

<p align="center"><img src="./docs/img/readme/build-banner.png" alt="基于开源构建" width="960" /></p>

<div align="center" style="overflow-x: auto;">

<table align="center" style="display: table; width: auto; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th>你的目标</th>
<th>使用开源基础</th>
<th>从这里开始</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>嵌入表格或文档</strong></td>
<td>为你的应用或智能体产品添加可编辑的 Office 界面，并通过 Facade API 接入你的数据。</td>
<td><a href="#quick-start">快速开始</a></td>
</tr>
<tr>
<td><strong>无编辑器处理内容</strong></td>
<td>在 Node.js 中复用内容插件、模型、命令和计算，用于编辑、快照和自动化任务。</td>
<td><a href="https://docs.univer.ai/guides/sheets/getting-started/node">Headless 指南</a></td>
</tr>
<tr>
<td><strong>开发自定义功能或编辑器</strong></td>
<td>复用引擎、UI 组件、插件边界、依赖注入和命令/撤销系统。参照现有功能扩展表格和文档，或开发你自己的编辑器。</td>
<td><a href="#open-source-architecture">开源架构</a></td>
</tr>
</tbody>
</table>

</div>

**跨功能协调编辑与撤销/重做。** 在筛选范围内插入一行会同时改变基础内容和筛选范围；撤销需要恢复两者。每个功能提供自己的变更和撤销数据，命令组合它们的执行和历史。架构讲解说明了如何扩展这些编辑工作流。

<a id="quick-start"></a>

### 快速开始：开源电子表格编辑器

在使用 Vite 等打包工具的浏览器应用中：

```bash
pnpm add @univerjs/presets @univerjs/preset-sheets-core
```

在初始化 Univer 之前创建容器：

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

你的页面现在包含一个电子表格编辑器。使用返回的 `univerAPI` 操作其内容。此示例使用开源包，无需商业 Univer 许可证或 Server SDK。

对于组件框架，保留 `createUniver` 返回的 `univer` 实例，并在组件卸载时调用 `univer.dispose()`。参见[生命周期指南](https://docs.univer.ai/guides/sheets/getting-started/lifecycle)。

预设组合插件并注册其 Facade API。如需手动控制，参见下方的 [Plugin 模式示例](#manual-plugin-composition)。[安装指南](https://docs.univer.ai/guides/sheets/getting-started/installation)涵盖两种模式、对等依赖和框架集成。

保持相互协调的 `@univerjs/*` 包版本一致。商业包必须使用匹配的发布线；独立发布的包（如图标）遵循其声明的兼容性。参见 [API 稳定性策略](./docs/API_STABILITY.md)。

<a id="connect-your-application-to-editable-content"></a>

### 将应用接入可编辑内容

Facade API 是面向应用的工作簿、工作表和区域接口。从快速开始继续，填充报价单、从应用代码更新数量，并读取重新计算后的总计：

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

const workbook = univerAPI.getActiveWorkbook()!
const sheet = workbook.getActiveSheet()

sheet.getRange('A1:D4').setValues([
  ['Item', 'Quantity', 'Unit price', 'Amount'],
  ['Seats',
```