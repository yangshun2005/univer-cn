# Sheets Filter

> OOXML 文档中有很多实现细节没有明确记录，或者很难被注意到。本文档记录了一些有趣且重要的细节。

## 架构设计

请参考同一文件夹中的 excalidraw 文件。

## Microsoft Excel 的细节

第一个有趣的细节是

## 历史工单

- [\[功能工单\] 工作表筛选](https://github.com/dream-num/univer/issues/1450)

## 自定义筛选

### OOXML 兼容性

在 OOXML 中，自定义筛选运算符数量有限（请参考 `CustomFilterOperator`），而其他运算符（包括 `startsWith` 和 `endsWith`，这类运算符的完整列表见 `ExtendCustomFilterOperator`）实际上是通过 OOXML 运算符的组合、`*?` 类正则模糊匹配、按值筛选、动态筛选等方式支持的。

我们采用同样的方法，而不是将 `ExtendCustomFilterOperator` 作为一等公民，因为这样更兼容 OOXML，也更容易实现 Excel 文件的导入/导出。

代价是需要实现 `ExtendCustomFilterOperator` 与组合之间的转换。但总体成本似乎可以接受。