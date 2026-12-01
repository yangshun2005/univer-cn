# 如何为 Facade API 贡献代码

Facade API 是 Univer 其他所有包的 API 层，帮助用户轻松使用 Univer。Facade API 的详细介绍请访问 [Facade API](https://docs.univer.ai/en-US/guides/sheets/getting-started/facade)。

Facade API 由多个类组成，如 `FUniver`、`FWorkbook` 和 `FRange` 等。可参考 Google 的 [AppScripts](https://developers.google.com/apps-script/reference/spreadsheet) 设计 Facade API。

请使用 JSDoc 为代码编写文档。例如：

```typescript
export class FWorkbook {
    /**
     * Get the active sheet of the workbook.
     * @returns The active sheet of the workbook
     */
    getActiveSheet(): FWorksheet | null {
        // ...
    }

    /**
     * Create a new worksheet and returns a handle to it.
     * @param name Name of the new sheet
     * @param rows How may rows would the new sheet have
     * @param column How many columns would the new sheet have
     * @returns The new created sheet
     */
    create(name: string, rows: number, column: number): FWorksheet {
        // ...
    }
}
```

## 同步 API 优先

- 对于异步 API，考虑：能否提取同步子 API，将二次确认等逻辑分离。
- 对于必须异步的 API，在方法名中注明，如 `addCommentAsync`。

## 链式调用原则

API 必须遵循链式调用原则：

- 具有 `modify` 语义的 API 应返回 `this`。
- 具有 `create` 语义的 API 应返回创建的实例。
- 具有 `delete` 语义的 API 应返回 `true/false`。

文档文本范围的起止偏移量固定。其编辑方法（包括 `FDocumentTextRange.replaceText()`）返回布尔值表示是否成功。长度变化的替换后，需先解析新范围再格式化替换内容。若返回原范围用于链式调用，将指向旧偏移量。

## 易于获取

所有 API/常量/枚举都应可通过 `univerAPI` 变量访问。

## 文档

强烈建议在现有 [Sheets Facade 指南](https://github.com/dream-num/documentation/blob/dev/content/guides/sheets/getting-started/facade.mdx) 旁为代码添加文档。更多指导请参阅[文档仓库](https://github.com/dream-num/documentation)。