# Univer 命名规范

为保证代码质量与一致性，请遵循以下准则。

## 文件与文件夹

文件名和文件夹名均使用 kebab-case。若文件包含 React 组件，则使用 PascalCase。例如：

```txt
// ✅
src/
  components/
    my-component/
      my-util.ts
      MyComponent.tsx

// 🚫
src/
  components/
    myComponent/
      myUtil.ts
      my-component.tsx
```

文件夹名用复数，文件名用单数。例如：

```txt
// ✅
src/
  services/
    util.ts

// 🚫
src/
  service/
    utils.ts
```

请使用约定的类型名，包括 .service、.controller、.menu、.command、.mutation 和 .operation。必要时可新增类型名，但注意不要过多。例如：

```txt
// ✅
src/
  services/
    log.service.ts
    user.service.ts
  controllers/
    log.controller.ts
    user.controller.ts
```

## 接口

接口名以大写 "I" 开头。例如：

```typescript
// ✅
export interface IMyInterface {}

// 🚫
export interface MyInterface {}
```

## 依赖注入 Token

有时需要定义依赖注入 token。请遵循以下命名规范：

```typescript
export const IYourServiceOrControllerName = createIdentifier<IYourServiceOrControllerName>('<package-name>.<your-service-or-controller-name>.(service|controller)');
```

例如：

```typescript
// ✅
export const ILogService = createIdentifier<ILogService>('core.log.service');

// 🚫
export const ILogService = createIdentifier<ILogService>('log-service');
```

## 插件名称

插件名统一为 `<BUSINESS_TYPE>_<PLUGIN_NAME>_PLUGIN` 格式。单词间用下划线分隔，并带后缀。例如：

```typescript
// ✅
export const SHEET_CONDITIONAL_FORMATTING_PLUGIN = 'SHEET_CONDITIONAL_FORMATTING_PLUGIN';

// 🚫
export const SHEET_CONDITIONAL_FORMATTING_PLUGIN = 'SHEET_CONDITIONAL_FORMATTING';

// 🚫
export const SHEET_CONDITIONAL_FORMATTING_PLUGIN = 'sheet-conditional-formatting-plugin';
```

### 插件类

插件类用 PascalCase，并以 `Univer` 为前缀。例如：

```typescript
// ✅
export class UniverFilterPlugin extends Plugin {}

// 🚫
export class FilterPlugin extends Plugin {}
```

### 资源键

资源键应与对应插件名一致。

## 命令

命令名遵循以下规范：

```typescript
export interface ISomeCommandParams {
    // Define the parameters here
}

export const SomeCommand: ICommand<ISomeCommandParams> = {
    id: '<business-type>.<command-type>.<command-name>',
};
```

例如：

```typescript
// ✅
export const SetSelectionFrozenCommand: ICommand<ISetSelectionFrozenCommandParams> = {
    id: 'sheet.command.set-selection-frozen', // note this should be in single format
}

// 🚫
export const SetSelectionFrozenCommand: ICommand<ISetSelectionFrozenCommandParams> = {
    id: 'sheets.command.set-selection-frozen',
}

// 🚫
export const SetSelectionFrozenCommand: ICommand<ISetSelectionFrozenCommandParams> = {
    id: 'SetSelectionFrozenCommand',
}
```

若命令为通用用途，`business-type` 应为插件名。例如：

```typescript
export const ResolveCommentCommand: ICommand<IResolveCommentCommandParams> = {
    id: 'thread-comment.command.resolve-comment',
}
```

## Id

在 camelCase 或 PascalCase 标识符中，用 `Id` 而非 `ID`（例如 `unitId`、`getUnitId`）。独立属性名 `id` 保持小写。

## 本地化键

### 语法

本地化键是以点分隔的路径。第一段是**包命名空间**，必须与包名一致。

```typescript
// ✅
'find-replace.button.confirm'
'sheets-filter-ui.permission.filterErr'

// 🚫
'button.confirm'                         // missing package namespace
'hyperLink.message.refError'             // namespace does not match package name
```

### 包命名空间

每个包有且仅有一个命名空间，且必须与包名一致。

| 包 | 命名空间 |
|---|---|
| `@univerjs/find-replace` | `find-replace` |
| `@univerjs/sheets-filter` | `sheets-filter` |
| `@univerjs/sheets-filter-ui` | `sheets-filter-ui` |
| `@univerjs/sheets-hyper-link` | `sheets-hyper-link` |
| `@univerjs/sheets-hyper-link-ui` | `sheets-hyper-link-ui` |

同一功能的核心层与 UI 层必须使用**不同**的命名空间。例如 `sheets-filter` 与 `sheets-filter-ui` 不得共用 `sheets-filter`。

### 禁止跨包引用

包不得引用第一段为其他包命名空间的键。

```typescript
// In @univerjs/sheets-filter
// 🚫 references a key from the UI package
localeService.t<LocaleKey>('sheets-filter-ui.panel.empty')

// In @univerjs/sheets-filter-ui
// 🚫 references a key from a common/utility package
localeService.t<LocaleKey>('sheets-ui.permission.dialog.filterErr')

// ✅ sink the key into your own locale file
localeService.t<LocaleKey>('sheets-filter-ui.permission.filterErr')
```

### 命名空间必须是唯一的根键

导出的本地化对象必须只含一个根键：包命名空间。所有翻译必须嵌套其下。

```typescript
// 🚫
const locale = {
    button: { confirm: 'OK' },            // unrelated top-level key
    'find-replace': { toolbar: '...' },
};

// ✅
const locale = {
    'find-replace': {
        toolbar: '...',
        button: { confirm: 'OK' },        // nested under the package namespace
    },
};
```

### 禁止共享/公共本地化桶

不要在工具包中创建 "common" 或 "shared" 命名空间（如 `button.*`、`permission.dialog.*`）供其他包使用。每个需要键的包都在自己的命名空间下定义。

```typescript
// 🚫 defined in @univerjs/sheets-ui for others to reuse
'permission.dialog.filterErr'

// ✅ defined locally in @univerjs/sheets-filter-ui
'sheets-filter-ui.permission.filterErr'

// ✅ defined locally in @univerjs/sheets-hyper-link-ui
'sheets-hyper-link-ui.permission.hyperLinkErr'
```

跨命名空间重复是可以接受的。