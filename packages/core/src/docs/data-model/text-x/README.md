# TextX

TextX 用于在 doc 中构建和序列化 `RichTextEditingMutation` 操作。doc 中有三种核心操作：插入、保留和删除。

TextX 类还包含操作操作方法，如 `insert`、`retain`、`delete` 和 `push` 方法，以及关联方法，如 `apply`、`invert`、`compose` 等。