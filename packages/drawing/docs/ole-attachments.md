# OLE 附件资源

OLE 绘图使用 `DrawingTypeEnum.DRAWING_OLE` 和带版本的 `UNIVER_OLE_ATTACHMENT_PLUGIN` 资源。每个实例都有独立的对象标识；文件以 SHA-256 寻址。该资源保留原始 Office 部件、可无损提取时保留独立文件、演示部件及关系。宿主转换器不执行也不自动导入附件。

`UniverDrawingPlugin` 为 Sheets、Docs 和 Slides 注册该资源，包括无头运行时。各绘图 UI 插件提供预览、下载、重命名和删除的图标按钮，并带本地化工具提示。菜单默认在绘图上方打开。紧凑的绘图标题可能换行或省略，但保留扩展名；标题不打开独立弹窗。绘图支持通过现有变更与撤销流水线调整位置和大小。导入的旋转会保留；OLE 工具栏不提供直接旋转、翻转和裁剪。预览状态属于本地 UI。

## JSON 与在线 Unit 传输

```ts
import { prepareOleSnapshot } from '@univerjs/drawing';

// JSON 可移植：原始字节和演示资源保留在快照中。
const portable = await prepareOleSnapshot(snapshot, 'json', undefined, attachmentIo);

// 保存 Unit 前，通过现有附件契约上传所有保留的二进制文件。
const online = await prepareOleSnapshot(snapshot, 'unit', targetUnitId, attachmentIo);
await saveUnitSnapshot(online);

// 传给 Office 导出器前，将在线附件解析为可移植模型。
const exportSnapshot = await prepareOleSnapshot(online, 'json', undefined, attachmentIo);
```

`attachmentIo.upload(file, targetUnitId)` 返回现有 `IBaseAttachment`，其 UUID 来源稳定且大小匹配。`attachmentIo.read(attachment, signal)` 使用应用已认证的附件读取器，并按需续签签名 URL。该辅助函数接受 UnitData 或原生交换 JSON 信封；它也会更新编码后的幻灯片元数据。它克隆输入，上传失败后不发布部分重写的快照。上传按顺序执行。应用负责 Unit 的保存/加载和附件保留；删除一个实例不会立即删除共享或历史二进制文件。

内联 JSON 无需上传服务。在线模式存储附件标识而非签名 URL。在导入/导出传输边界使用该辅助函数；常规 Unit 保存会保留这些引用。Office 导出要求解析所有引用文件；缺失或损坏的字节会显式报错。版本 1 资源限制为 50 MiB，包含 JSON/Base64 开销。

### 服务端创建与导出边界

服务端必须同时使用支持 OLE 的绘图模型和原生交换实现。仅升级浏览器无法在服务端物化或 Office 导出中保留 OLE。在无头运行时注册绘图模型插件，以便资源保存/检查点操作保留附件记录。

将 Office 文件导入在线 Unit 时，先分配最终 Unit ID，通过应用附件存储传输保留的二进制文件，再用准备好的数据创建 Unit。服务端存储适配器可在创建时分配这些文件，如同处理嵌入图片。要求 Unit 已存在的浏览器附件端点必须保留该校验；不要为让创建前上传成功而放宽。准备和创建成功前不得暴露新 Unit。上传失败可能留下未引用文件，交由应用常规附件清理，但不得发布部分准备的模型。

Office 导出前，通过 Server SDK 物化 Unit，并调用 `prepareOleSnapshot(..., 'json', undefined, attachmentIo)` 将每个 UUID 解析为已验证字节。将含未解析 UUID 的快照直接传给原生导出器不是完整的导出集成。JSON 导入/导出保持字节内联，无需附件上传器。原生 SDK 信封可能包含 `Uint8Array` 元数据、工作表块或 UTF-8 资源数据；辅助函数保留这些表示并复制其缓冲区，不改变调用方数据。它不重新分配 Unit 标识。

## 预览集成

Pro 协作客户端提供适配器，使用现有附件上传/签名/读取请求。它将显式目标 Unit 传给共享附件上传器，与当前聚焦的 Unit 无关。在现有绘图插件上配置导航，并用应用的交换端点注册现有交换客户端：

```ts
import { UniverDrawingPlugin } from '@univerjs/drawing';
import { UniverExchangeClientPlugin } from '@univerjs-pro/exchange-client';

univer.registerPlugin(UniverDrawingPlugin, {
    ole: {
        getLink: (unitId, type) => `/viewer?unit=${encodeURIComponent(unitId)}&type=${type}`,
    },
});
univer.registerPlugin(UniverExchangeClientPlugin, exchangeEndpoints);
```

示例中的 `/viewer` 路由属于应用；请替换为应用官方的 Unit Viewer 路由。为三个宿主统一配置一次 `getLink`。它必须同步返回相对或绝对 HTTP(S) URL；当 Sheet、Doc 和 Slide 路由不同时，使用第二个 `type` 参数。没有默认应用路由。无解析器时，在线操作保持隐藏；预览和下载遵循各自能力。

现有交换客户端安装惰性 `ole.convertOffice` 和 `ole.convertToOnline` 回调，以及精确 Unit 的 `ole.isCollaborative(unitId)` 检查，并保留应用覆盖。它包含传输和转换逻辑，不导入 UI 或 DOM 包，因此其常规入口在 Node.js 中仍可用。没有额外的 OLE 交换包或插件注册。在线附件将稳定文件 ID 和源 Unit ID 提交给现有导入/任务端点；浏览器不读取或上传其字节。内联 JSON 字节上传一次。服务端必须授权持久附件引用，可使用 `UniverAttachmentImportService` 及其常规附件和 Unit 创建适配器。JSON 预览端点从不创建持久化 Unit。

通用 Drawing UI 负责附件操作、对话框和隔离的临时查看器生命周期。现有产品 UI 模块提供无状态只读渲染器：

| 目标附件 | 所需渲染器模块 |
| --- | --- |
| XLS/XLSX | `@univerjs/sheets-drawing-ui` |
| DOC/DOCX | `@univerjs/docs-drawing-ui` |
| PPT/PPTX | `@univerjs-pro/slides-ui` |

加载对应现有产品 UI 模块及其常规样式和语言资源以启用跨类型预览。例如，Sheet 应用需加载 Doc UI 才能预览 Word 附件。加载模块后，其渲染器在任何目标类型 Unit 存在前即可用；无需额外 OLE 插件注册。临时查看器打开时注册该产品的常规插件。应用可改为提供 `ole.previewOffice` 或 `ole.createOfficePreview`。若渲染器缺失，预览在附件读取或转换请求前禁用，并显示本地化说明。下载和在线转换保留各自独立的能力检查。PDF 和受支持的图片预览使用现有原生预览对话框。

仅协作宿主中受支持的 Office 附件显示“转换为在线电子表格/文档/幻灯片”。PDF、未知二进制文件和不可用本地链接保留为附件。只读宿主无法创建在线 Unit 引用。现有引用仍可打开，受目标常规认证和权限约束。

导入成功后，宿主绘图命令仅保存 `oleOnlineUnit: { unitId, type }` 与 `oleAttachmentId`。Slides 将该字段存储在 OLE 页面元素上。这些字段通过现有绘图变更、协作和撤销/重做传递。快照传输在两种模式下均保留元数据。URL 不持久化：每次显式打开操作调用当前 `getLink(unitId, type)`，包括完成通知。遗留存储的 `url` 字段保持不变并被忽略，不回退到旧地址。保留的原始文件不变；Office 导出继续嵌入该原始文件，而非在线文档的后续编辑。Unit 引用不包含转换后文档的可移植副本。

转换进度保留在源页面上，从不预先打开标签页或自动导航。Unit 引用保存后，持久完成通知提供“打开”。点击它或绘图工具栏的打开操作会解析当前 URL 并在新标签页打开，不再次导入。若服务端创建 Unit 后保存引用失败，同一 UI 会话保留该结果并重试持久化，不再次导入。删除 OLE 绘图或关闭其宿主会停止本地等待；不会删除已创建的独立在线 Unit。若浏览器阻止新标签页，引用仍可通过打开操作访问。

Office 预览仍是隔离的只读临时 Univer 实例。即使父级为协作模式，它也显式禁用在线转换。所有 OLE 操作工具提示和错误消息定义在 19 个绘图 UI 语言区域中。

## 紧凑附件工具栏

共享 OLE 工具栏是一行图标按钮：预览、下载、可选在线转换/打开、重命名，然后分隔符和删除。只读宿主隐藏重命名和删除。附件文件名保留在 Canvas 标题和工具栏可访问名称中；不参与工具栏布局。没有文件名悬停工具提示。点击标题选中对象并使用同一工具栏；从不打开独立名称查看器。操作工具提示保持在其按钮上方。可编辑本地工具栏为 159 × 40 CSS 像素；协作 Office 工具栏为 195 × 40 CSS 像素。

Sheet、Doc 和 Slide 宿主使用 `@univerjs/drawing-ui` 的共享 `OleObject` Canvas 组件。它复用现有引擎图片几何、裁剪和命中测试，其 OLE 渲染路径跳过原生位图加载和缓存。文件类型图标使用内置静态矢量路径，标题使用当前缩放和设备像素比的 Canvas 文本。两者均无背景面板。此渲染器从不解析用户提供的 SVG。导入的对象几何保留；图标在该几何内保持宽高比。静态图形和标题保留在 Canvas 上；仅显式重命名编辑器和操作控件使用临时 UI 覆盖层。

重命名将工具栏替换为对象上方的输入框，带固定扩展名和显式保存/取消按钮。Enter 保存，Escape 取消，组合输入 Enter 被忽略。输入框内的剪贴板操作保持原生文本操作；不会粘贴到 Slide 画布。名称必须非空，最多 255 个 Unicode 字符（含扩展名），不能包含控制/路径字符或以点结尾。每实例的 `oleFileName` 字段覆盖显示名称和默认下载名称。原始文件记录、SHA-256 和字节不变，因此共享这些字节的其他实例保留各自名称。绘图命令通过常规变更和撤销/重做持久化名称；JSON 和 Unit 快照传输均保留。重命名不改变已转换在线 Unit 的标题。Office 导出保留原始 OLE 二进制和演示部件；未实现重写其原生标题元数据以匹配覆盖值。

在线转换在源页面通知中保持不确定进度条和本地化的读取/上传、转换、创建和保存阶段可见。关闭 Unit 或删除其绘图会立即清除此 UI 并停止等待；已提交的服务端工作不回滚。为大型文档配置现有交换任务超时。删除使用危险悬停色；常规、聚焦和深色使用现有主题令牌。三个产品适配器均将工具栏定位在附件上方，间距 8 px。