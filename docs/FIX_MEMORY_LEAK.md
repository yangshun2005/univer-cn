# 如何修复内存泄漏

## 如何排查内存泄漏

启动工作台，从导航栏中选择能复现泄漏的最小路由：

```shell
pnpm dev
```

在 Chrome DevTools 中采集基线堆快照，执行相关操作，然后在 Console 中销毁已挂载的实例：

```javascript
window.univer?.dispose();
delete window.univer;
delete window.univerAPI;
document.querySelector('#app')?.replaceChildren();
```

强制垃圾回收，再采集一次快照。每次测量之间刷新页面，确保从全新的测试环境开始。

## 内存泄漏的常见原因

### 忘记销毁订阅

例如：dream-num/univer@6423ff8/packages/sheets-drawing-ui/src/controllers/sheet-drawing-update.controller.ts#L244

**修复方法**：请记得销毁订阅。

### 在单例模块中获取当前 unit

在单例模块中获取当前 unit 并订阅它，很容易导致内存泄漏。单例模块指注册在 Univer 根注入器中的模块，而非渲染单元持有的注入器。

例如，参见[泄漏修复前的历史实现](https://github.com/dream-num/univer/blob/7550f1cef8c7ff17caecba7ac3305dd56b30b62e/packages/sheets-drawing-ui/src/services/canvas-float-dom-manager.service.ts#L433-L468)。

**修复方法**：请考虑将相关逻辑抽取到 `IRenderModule` 中。

### `useEffect` 或 `useMemo` 的依赖数组包含大对象

React 会将依赖数组保留在内存中，因此把大对象放入数组会导致内存泄漏。

例如：https://github.com/dream-num/univer/blob/6423ff8ede75ae7b2e003fff99fd9866aa18f1dd/packages/sheets-ui/src/views/sheet-container/SheetContainer.tsx#L88

**修复方法**：请考虑在依赖数组中使用 `unitId`。

## 如何排查 Node.js 的内存泄漏

TODO @wzhudev