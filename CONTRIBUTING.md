<!-- https://univer.ai/guides/sheet/contributing/ -->

# Univer 贡献指南

欢迎，感谢你有兴趣为 Univer 做贡献！

加入 Univer 社区前，请先阅读我们的[行为准则](./CODE_OF_CONDUCT.md)。

## 提问

使用 Univer 时遇到问题，可以在以下社区寻求帮助：

- [Discord 社区](https://discord.gg/z3NKNT6D2f)
- [GitHub Discussions](https://github.com/dream-num/univer/discussions)
- 加入 Univer 中文社区（请扫描[此处](https://univer.ai/contact)的二维码）

## 报告 Issue

使用 Univer 时遇到问题或有建议，欢迎在 GitHub Issues 中提出，我们会及时回复。

为了更好地帮助你，建议：

- 提交 Issue 前，先搜索是否已有人提出类似问题。
- 我们提供了 [Issue 模板](https://github.com/dream-num/univer/issues/new/choose)，请尽量填写完整信息，便于我们快速定位问题。
- 请尽量用英文描述问题，这样能让更多人参与讨论。我们也会尽量用英文回复，以惠及更广泛的受众。

> 如果你是第一次提交 Issue，建议先阅读[如何聪明地提问](http://www.catb.org/~esr/faqs/smart-questions.html)和[如何有效地报告 Bug](https://www.chiark.greenend.org.uk/~sgtatham/bugs.html)。写好的 Bug 报告既帮我们也帮你！

## 贡献代码

### 安装依赖

Univer 的开发需要 Node.js >= 22.18 和 pnpm >= 11，请确认已安装正确版本。

```shell
git clone https://github.com/dream-num/univer
cd univer

# install package manager pnpm
npm i -g pnpm

# install dependencies
pnpm install
```

### 启动开发服务器

```shell
pnpm dev
```

### 架构

请参阅[架构](https://docs.univer.ai/guides/recipes/architecture/univer)，以及 [ISOMORPHIC.md](./docs/ISOMORPHIC.md) 了解如何搭建插件。

关于公共 API 的兼容性预期、实验性 API、内部 API 和弃用规则，请阅读 [API_STABILITY.md](./docs/API_STABILITY.md)。

### 源码组织

仓库结构如下：

```txt
.
├── common/ shared configuration, mock data, Storybook, and utilities
├── docs/ documentation
├── examples/ all-in-one Vite workbench for browser development
├── packages/ Univer core and plugins
├── presets/ curated plugin collections
└── tests/ additional integration test projects
```

插件的文件结构应按如下方式组织：

```txt
|- common/
|- models/
|- services/
|- commands/
  |- commands/
  |- mutations/
  |- operations/
|- controllers/
|- views/
  |- components/
  |- parts/
|- plugin.ts
|- index.ts
```

文件可导入的路径有一些限制：

- common 不能导入其他文件夹中的文件
- models 只能导入 common 中的文件
- services 只能导入 models 和 common 中的文件
- commands 只能导入 common、models 和 services 中的文件

重构过程中，建议移除 `Enum`、`Interface`、`Basics`、`Shared` 等遗留文件夹。

避免创建桶文件导入（index.ts），除非它是插件的主根 index.ts 文件。

#### 桌面端与移动端

自 2024 年 6 月起，我们新增了对移动平台的实验性支持。此后，所有 UI 插件都应按运行平台拆分 UI 相关代码：

```txt
|- controllers/
  |- render-controllers/
    |- common/
    |- desktop/
    |- mobile/
|- views/
  |- components/
    |- common/
    |- desktop/
    |- mobile/
  |- parts/
    |- common/
    |- desktop/
    |- mobile/
```

### 建立上下文关联

作为软件工程团队（以及社区）的一员，建立良好的上下文关联对有效贡献至关重要。提供相关资源的链接能极大帮助他人理解上下文。请考虑以下做法：

- 在提交信息中包含对应 Issue 的链接。
- 在代码中留下带相关上下文链接的注释。
- 尽可能直接在代码库中记录重要信息。

采用这些做法，可以增强协作，帮助社区更好地理解代码库。

### 命名规范

请参阅 [Univer 命名规范](./docs/NAMING_CONVENTION.md)。

### 提交 Pull Request

合并 Pull Request 前，请确保满足以下要求：

- 所有测试通过。ESLint（含格式检查）通过。
- 测试覆盖率未下降。

我们为 Pull Request 提供预览部署。点击 "View Deployment" 区域的 "Preview" 链接即可查看。

### Storybook

我们使用 Storybook 隔离开发和测试组件。它是隔离开发 UI 组件的利器，能提升组件复用性、可测试性和开发效率。可用以下命令启动 Storybook：

```shell
pnpm storybook:dev
```

提交新的 Pull Request 后，会自动生成 Storybook 部署。点击 "View Storybook" 区域的 "Preview" 链接即可查看。

### 调试

我们提供了一些 Visual Studio Code（vscode）任务，帮助你在 vscode 中调试。

启动开发服务器后，你可以启动 Edge 或 Chrome 实例并在 vscode 中调试，直接在 vscode 中调试！

![image](https://github.com/dream-num/univer/assets/12122021/25da436c-2155-4ea0-8646-ff3b3dc23112)

### 单元测试

为保证代码质量、放心推进，我们要求所有代码都必须有单元测试覆盖。我们使用 vitest 作为单元测试框架。可用以下命令运行单元测试：

```shell
pnpm test
```

此外，借助 vscode 及其丰富的生态，你可以直接在 vscode 中调试单元测试。请安装我们推荐的扩展，侧边栏会出现调试按钮。`vitest.workspace.ts` 中的 `packages/*` glob 会自动包含 `packages/` 下新建的插件。

![vitest](./docs/img/vitest.png)

### 浏览器工作台

`pnpm dev` 启动一个 Vite 工作台，包含懒加载的 Sheets 和 Docs 路由。使用导航栏或 `#sheets`、`#docs` URL 切换产品；同一时间只挂载一个 Univer 实例。设置菜单提供所有内置语言、LTR/RTL 方向、区域、主题、外观、功能区、UI 框架和缩放控制。偏好设置存储在 localStorage 中，通过运行时 API 应用到当前实例，无需重新挂载。开发语言数据按需加载，未使用的产品和语言图不会留在 Vite 内存中。端到端测试套件应使用本仓库之外的已构建包，而不是将测试耦合到源码示例。

### 构建预览

构建生产产物，检查源码与编译输出的差异：

```shell
pnpm build
pnpm dev:umd
```

### 整洁代码

> 程序是写给人读的，只是偶尔让计算机执行。——Harold Abelson

- 不要暴露不必要的属性或方法。
- 将相关方法或属性放在一起，不要总用空行分隔。
- 变量命名保持一致，以保持概念一致。

参考：

- [让代码可读](https://www.notonlycode.org/make-your-code-readable/)

### 新建包

使用我们的 CLI 工具创建新包：

```shell
# pnpm
pnpm create @univerjs/cli init <project-name>

# npm
npm create @univerjs/cli init <project-name>
```

### 如何为 Facade API 做贡献

请参阅[如何为 Facade API 做贡献](./docs/CONTRIBUTING-FACADE.md)。

### 弃用 API

请遵循 API 稳定性政策中的[弃用要求](./docs/API_STABILITY.md#deprecated)，处理 JSDoc 注解、运行时警告和迁移指引。移除或以不兼容方式更改已弃用的 API 仍需[破坏性变更通知](./docs/API_STABILITY.md#breaking-changes)。