# @univerjs/thread-comment

[![npm version](https://img.shields.io/npm/v/@univerjs/thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/thread-comment)
[![license](https://img.shields.io/npm/l/@univerjs/thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/thread-comment)
[![downloads](https://img.shields.io/npm/dm/@univerjs/thread-comment?style=flat-square)](https://npmjs.com/package/@univerjs/thread-comment)

`@univerjs/thread-comment` 提供共享的线程评论模型、命令和服务，供各产品专属评论包在其之上构建。

## 包概览

| 包 | UMD 全局变量 | CSS | 语言资源 | Facade 入口 | Worker 入口 |
| --- | --- | :---: | :---: | :---: | :---: |
| `@univerjs/thread-comment` | `UniverThreadComment` | 否 | 否 | 是 | 否 |

## 安装

```sh
pnpm add @univerjs/thread-comment
# or
npm install @univerjs/thread-comment
```

## 使用

先按文档类型完成[集成配置](https://docs.univer.ai/)，包括所需的插件、样式和语言资源。以下代码假定该配置已完成。

```ts
import { UniverThreadCommentPlugin } from '@univerjs/thread-comment';
import '@univerjs/thread-comment/facade';

univer.registerPlugin(UniverThreadCommentPlugin);

const openComments = univerAPI.getComments({
  authorIds: ['review-agent'],
  anchorKinds: [univerAPI.Enum.ThreadCommentAnchorKind.SLIDE_ELEMENT],
  resolved: false,
});
```

所有可评论目标均使用稳定 ID 和统一的查询词汇：

| 产品目标 | 产品 Facade | `ThreadCommentAnchorKind` |
| --- | --- | --- |
| 表格单元格 | `FRange.addCommentAsync()` | `SHEET_CELL` |
| 表格图片、图表或形状 | 元素 `createCommentAsync()` | `SHEET_DRAWING` |
| 文档文本范围 | `FDocumentTextRange.createCommentAsync()` | `DOC_TEXT_RANGE` |
| 文档图片、图表或形状 | 元素 `createCommentAsync()` | `DOC_DRAWING` |
| 幻灯片形状、文本、图片、图表、表格或组合 | `FPageElement.createCommentAsync()` 或 `FSlide.createElementCommentAsync()` | `SLIDE_ELEMENT` |
| 幻灯片自由位置 | `FSlide.createPositionCommentAsync()` | `SLIDE_POSITION` |
| 白板形状、文本、图片、图表、表格、连接线、思维导图或墨迹 | `FBoard.createElementCommentAsync()` | `BOARD_ELEMENT` |
| 白板自由位置 | `FBoard.createPositionCommentAsync()` | `BOARD_POSITION` |
| Grid、看板、画廊、日历或甘特图中的 Base 记录 | `FBaseTableRecord.createCommentAsync()` | `BASE_RECORD` |

产品 Facade 负责创建和定位锚定线程。线程生命周期操作使用共享 Facade：

```ts
const record = univerAPI.getActiveBase()?.getTables()[0]?.getRecords()[0];
const [thread] = record ? await record.listCommentsAsync() : [];
if (thread) {
  await univerAPI.replyCommentAsync({
    unitId: thread.unitId,
    subUnitId: thread.subUnitId,
    threadId: thread.threadId,
    content: 'Verified.',
    id: 'review-record-1-reply',
  });
  await univerAPI.resolveCommentAsync({
    unitId: thread.unitId,
    subUnitId: thread.subUnitId,
    commentId: thread.root.id,
  });
}
```

`personId` 默认取 `UserManagerService` 中的当前身份。Agent 与人类身份有意共用同一用户管理边界。

## 集成说明

`@univerjs/sheets-thread-comment`、`@univerjs/docs-thread-comment-ui` 等产品专属包均构建在此共享层之上。

## 资源

- [文档](https://docs.univer.ai)
- [NPM 包](https://npmjs.com/package/@univerjs/thread-comment)
- [GitHub 仓库](https://github.com/dream-num/univer)