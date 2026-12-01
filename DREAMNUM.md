# dream-num/univer

> 开源、同构的办公 SDK，用于在浏览器和 Node.js 中构建可嵌入的电子表格和文档体验。

## 职责

### 负责

- 开源 Univer 运行时、插件系统、命令与服务基础设施、Facade API、公式引擎和 Canvas 渲染引擎。参见[仓库概览](README.md#-what-is-univer)。
- Sheets 和 Docs 的开源模型、编辑能力和 UI 插件，包括共享绘图、评论、校验、格式化和本地化基础设施。参见[开源能力边界](README.md#-open-source-and-pro)。
- 浏览器、Node.js 和 Web Worker 集成路径，以及基于 React 的 UI 和 Vue 3、Web Component 适配器。参见[兼容性与集成概览](README.md#-compatibility)。
- 一方开源包预设，以及用于验证 SDK 的示例和测试项目。参见[工作区定义](pnpm-workspace.yaml)和[仓库指南](README.md#-repository-guide)。
- 稳定、实验性、内部和已弃用接口的公共 API 兼容规则。参见 [API 稳定性策略](docs/API_STABILITY.md)。

本仓库不负责 Univer Pro 的商业协作、导入/导出、服务端或企业能力；这些属于独立的扩展层，详见[开源与 Pro 边界](README.md#-open-source-and-pro)。

## 提供

- `@univerjs/core`、`@univerjs/engine-formula` 和 `@univerjs/engine-render` — 核心运行时与数据模型、Facade API、公式计算和共享渲染。契约：[包清单](packages/core/package.json)和 [API 参考](https://docs.univer.ai/reference/classes/univer)。
- `@univerjs/sheets`、`@univerjs/docs` 及其 UI 和功能包 — 可组合的办公模型、插件和编辑界面。契约：[包目录](packages)和 [API 稳定性规则](docs/API_STABILITY.md)。
- `@univerjs/presets` 和 `@univerjs/preset-*` — 面向浏览器和 Node.js 集成的精选插件集合。契约：[预设包](presets/packages)和[预设模式指南](README.md#-quick-start)。
- `@univerjs/ui-adapter-vue3` 和 `@univerjs/ui-adapter-web-component` — 用于集成 Univer UI 服务的框架适配器。契约：[Vue 3 适配器](packages/ui-adapter-vue3/README.md)和 [Web Component 适配器](packages/ui-adapter-web-component/README.md)。
- `sync-univer` 仓库分发事件 — 变更到达 `dev` 后通知独立的 Univer Pro 仓库。契约：[分发工作流](.github/workflows/dispatch-sync-univer-pro.yml)。

## 依赖

- [`dream-num/univer-icons`](https://github.com/dream-num/univer-icons) — 负责 Univer UI 包使用的 React 图标组件和 SVG 资源。契约：[`@univerjs/ui` 清单](packages/ui/package.json)和 [SVG 资源依赖](packages/sheets-conditional-formatting/package.json)。
- [`jikkai/verso`](https://github.com/jikkai/verso) — 负责用于 Univer 包版本管理和打标签的工作区发布 CLI。契约：[根包清单](package.json)。

## 权威来源

- **产品文档：**[docs.univer.ai](https://docs.univer.ai)。
- **API 参考：**[Univer Facade API](https://docs.univer.ai/reference/classes/univer)。
- **开发指南：**[README.md](README.md) 和 [CONTRIBUTING.md](CONTRIBUTING.md)。
- **包契约：**[`packages/`](packages)、[`presets/`](presets) 和 [API 稳定性策略](docs/API_STABILITY.md)。
- **包发布来源：**[npm 发布工作流](.github/workflows/release-npm.yml)。
- **安全策略：**[SECURITY.md](SECURITY.md)。

## 更新契约

当以下任一事实发生变化时，需在同一次变更中更新本文件：

- 仓库职责或边界；
- 对外跨仓库依赖；
- 公共包、API、协议、事件、镜像或数据契约；
- 部署来源、运行手册或数据分类。