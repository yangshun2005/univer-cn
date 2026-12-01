# 更新日志

## [1.0.0-beta.2](https://github.com/dream-num/univer/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2026-08-22)

### 新特性

* **core:** 新增流式富文本链接 API ([bc72e1f](https://github.com/dream-num/univer/commit/bc72e1f1f))，并导出 lodash 的 `setWith` 辅助函数 ([f37937c](https://github.com/dream-num/univer/commit/f37937c4e))

### 性能优化

* **engine-formula:** 优化共享公式查找 ([9251e0d](https://github.com/dream-num/univer/commit/9251e0d30))
* **sheets:** 去重浮动 DOM 缩放更新 ([d3114d8](https://github.com/dream-num/univer/commit/d3114d89f))

### 问题修复

* **docs:** 保留列表标记样式、图片裁剪、超链接交互、浮动绘图、文本布局和打印准备 ([a66bbae](https://github.com/dream-num/univer/commit/a66bbae18), [f24306c](https://github.com/dream-num/univer/commit/f24306c35), [07d42e3](https://github.com/dream-num/univer/commit/07d42e36e), [e84e978](https://github.com/dream-num/univer/commit/e84e978ef), [7248730](https://github.com/dream-num/univer/commit/72487307c), [9954e52](https://github.com/dream-num/univer/commit/9954e5274))
* **sheets:** 保留单元格样式、规范化冻结数据、校验粘贴的数字格式，并稳定条件格式和编辑器历史记录 ([5585cff](https://github.com/dream-num/univer/commit/5585cfff1), [e635af8](https://github.com/dream-num/univer/commit/e635af8a7), [7b9b8fb](https://github.com/dream-num/univer/commit/7b9b8fb0e), [5410a1a](https://github.com/dream-num/univer/commit/5410a1a75), [45377b1](https://github.com/dream-num/univer/commit/45377b158), [1d4112c](https://github.com/dream-num/univer/commit/1d4112c46))
* **ui/embed:** 稳定运行时所有权、打印准备、移动端服务注册和根工作台表面作用域 ([dc06ed8](https://github.com/dream-num/univer/commit/dc06ed889), [bbad43f](https://github.com/dream-num/univer/commit/bbad43f70), [8c856a5](https://github.com/dream-num/univer/commit/8c856a5bc), [ee000ad](https://github.com/dream-num/univer/commit/ee000ad14))
* **render/drawing:** 解析打印和画布渲染的主题颜色、重绘并裁剪滚动副本，并保留绘图 z-order 和选择行为 ([603016f](https://github.com/dream-num/univer/commit/603016f6a), [4933359](https://github.com/dream-num/univer/commit/49333595c), [5885b67](https://github.com/dream-num/univer/commit/5885b675b), [8a70e42](https://github.com/dream-num/univer/commit/8a70e42b1), [7f671e4](https://github.com/dream-num/univer/commit/7f671e4db), [60890d7](https://github.com/dream-num/univer/commit/60890d786))
* **accessibility/RTL/comments:** 改进图库和分页器的无障碍性、公式范围选择的 RTL 布局，以及线程选择和本地化 ([c40c116](https://github.com/dream-num/univer/commit/c40c1165e), [b2cd404](https://github.com/dream-num/univer/commit/b2cd4049f), [fd88260](https://github.com/dream-num/univer/commit/fd88260ce), [c0906a3](https://github.com/dream-num/univer/commit/c0906a3a4))

## [1.0.0-beta.1](https://github.com/dream-num/univer/compare/v1.0.0-beta.0...v1.0.0-beta.1) (2026-08-15)

### 新特性

* **theme/core:** 新增深色主题支持，通过 Facade 暴露主题控制，并新增通用单位存在适配器 ([b838449](https://github.com/dream-num/univer/commit/b83844961), [dae6d8f](https://github.com/dream-num/univer/commit/dae6d8f40), [e47c8fa](https://github.com/dream-num/univer/commit/e47c8faf3))
* **docs:** 新增文档统计、文档名称设置器、文本前背景扩展，并导出列表类型选择器 ([60c9628](https://github.com/dream-num/univer/commit/60c9628dd), [0b9c6f1](https://github.com/dream-num/univer/commit/0b9c6f173), [4636f66](https://github.com/dream-num/univer/commit/4636f66a0), [783638c](https://github.com/dream-num/univer/commit/783638c3d))
* **sheets/ui:** 新增文本转数字提醒、嵌入式演示标签页、并发运行时作用域解析、自适应工具栏弹窗，以及分组 emoji 肤色变体 ([7c20c35](https://github.com/dream-num/univer/commit/7c20c355b), [fa702ad](https://github.com/dream-num/univer/commit/fa702adaa), [36575dd](https://github.com/dream-num/univer/commit/36575dd71), [83e48d9](https://github.com/dream-num/univer/commit/83e48d927), [95320cc](https://github.com/dream-num/univer/commit/95320cc27))
* **render/drawing/core:** 支持变换器控制层、绝对绘图 z-order、Base 文本预览命中测试，并改进撤销/重做历史处理 ([0d524ee](https://github.com/dream-num/univer/commit/0d524ee46), [2693cdf](https://github.com/dream-num/univer/commit/2693cdf4e), [f178881](https://github.com/dream-num/univer/commit/f17888196), [9f0cad6](https://github.com/dream-num/univer/commit/9f0cad68f))

### 性能优化

* **engine-render:** 缓存复杂 SVG 光栅、在变换期间复用形状缓存，并适配滚动条寻道渲染 ([a49557e](https://github.com/dream-num/univer/commit/a49557e08), [09a0772](https://github.com/dream-num/univer/commit/09a077211), [823663e](https://github.com/dream-num/univer/commit/823663e32))
* **sheets/docs:** 跳过不可见文本工作、用范围操作替代对象矩阵查询、优化大表格滚动，并合并文档刷新 ([bf9940c](https://github.com/dream-num/univer/commit/bf9940c2a), [2423350](https://github.com/dream-num/univer/commit/24233500a), [4f74db6](https://github.com/dream-num/univer/commit/4f74db67a), [0a8432f](https://github.com/dream-num/univer/commit/0a8432f81))

### 问题修复

* **formula:** 使查找、表格、隐式交集和 `PERCENTOF` 语义与 Excel 对齐，同时保留 Base 和外部表格引用 ([bcf059a](https://github.com/dream-num/univer/commit/bcf059aa8), [9940766](https://github.com/dream-num/univer/commit/994076619), [f974894](https://github.com/dream-num/univer/commit/f9748943d), [ef49abd](https://github.com/dream-num/univer/commit/ef49abd9c))
* **docs:** 改进传统布局、列表标记样式、原子结构删除、表格选择、文档风味背景、覆盖层和滚动 ([b930f76](https://github.com/dream-num/univer/commit/b930f76e6), [dad0ab7](https://github.com/dream-num/univer/commit/dad0ab75b), [7bc5fc4](https://github.com/dream-num/univer/commit/7bc5fc421), [2bdddf6](https://github.com/dream-num/univer/commit/2bdddf669), [770642a](https://github.com/dream-num/univer/commit/770642a03), [f2aa09b](https://github.com/dream-num/univer/commit/f2aa09b61), [889d109](https://github.com/dream-num/univer/commit/889d10961))
* **ui/embed:** 改进 RTL 布局、约束画布弹窗、防止浏览器缩放、保留嵌入编辑状态和宿主，并在工作簿存在前延迟 Facade 指针事件 ([185b916](https://github.com/dream-num/univer/commit/185b9169a), [fc73e51](https://github.com/dream-num/univer/commit/fc73e5179), [5a8680f](https://github.com/dream-num/univer/commit/5a8680fba), [fe5cc4d](https://github.com/dream-num/univer/commit/fe5cc4d07), [151f828](https://github.com/dream-num/univer/commit/151f8283a), [765afaf](https://github.com/dream-num/univer/commit/765afaf76))
* **sheets/drawing:** 写入 Excel 兼容的剪贴板 HTML、修正网格线和滚动条主题、预览单元格图片、渲染图表选项图标，并稳定绘图交互和弹窗边界 ([04a7e8e](https://github.com/dream-num/univer/commit/04a7e8ee6), [2cfea02](https://github.com/dream-num/univer/commit/2cfea02f7), [cca8d19](https://github.com/dream-num/univer/commit/cca8d1918), [ca07bd9](https://github.com/dream-num/univer/commit/ca07bd938), [41f3d4d](https://github.com/dream-num/univer/commit/41f3d4d02), [26404c5](https://github.com/dream-num/univer/commit/26404c5fb))

## [1.0.0-beta.0](https://github.com/dream-num/univer/compare/v1.0.0-alpha.8...v1.0.0-beta.0) (2026-08-05)

### 问题修复

* **conditional-formatting:** 在布局中保留包装器错误 ([#7421](https://github.com/dream-num/univer/issues/7421)) ([cb0560d](https://github.com/dream-num/univer/commit/cb0560db15958fbd55f56723c0ffc795032a916b))
* **drawing:** 在 RTL 中正确定位图片弹窗 ([#7420](https://github.com/dream-num/univer/issues/7420)) ([a91b255](https://github.com/dream-num/univer/commit/a91b255a1a05d6a31f3a5e0a67cda328fcf03d9e))
* **design:** 在 RTL 中保留图库控件 ([#7419](https://github.com/dream-num/univer/issues/7419)) ([01c30db](https://github.com/dream-num/univer/commit/01c30db9aa8d38a45b2aa5e6351cf1f099d830d5))
* **core:** 移除不支持的 Base 字段类型 ([#7415](https://github.com/dream-num/univer/issues/7415)) ([56e7523](https://github.com/dream-num/univer/commit/56e7523259384f3f21b8422e6ac5c97c94dc4eff))
* **docs:** 防止 TextRange 偏移跨列累积 ([#7411](https://github.com/dream-num/univer/issues/7411)) ([62df11c](https://github.com/dream-num/univer/commit/62df11c83e211289678c64f9d1009ea96f19ad35))
* **core:** 改进富文本构建器一致性 ([#7410](https://github.com/dream-num/univer/issues/7410)) ([891a0c4](https://github.com/dream-num/univer/commit/891a0c4453692bbcc2415167057b1ad5df0ac909))
* 支持 Chrome 88 浏览器兼容性 ([#7409](https://github.com/dream-num/univer/issues/7409)) ([8836815](https://github.com/dream-num/univer/commit/88368150ec89a7af314692f5e39d68691f93c303))
* **ui:** 避免在移动应用中加载桌面 UI ([#7406](https://github.com/dream-num/univer/issues/7406)) ([7e1e8df](https://github.com/dream-num/univer/commit/7e1e8dfa4e4a67938f73a1240599a7dff23b98eb))
* **ui:** 防止侧边栏内容溢出 ([#7402](https://github.com/dream-num/univer/issues/7402)) ([40c85e1](https://github.com/dream-num/univer/commit/40c85e1cc0eb6469c37eafef098ddd3d38808cdd))
* **docs-drawing:** 在撤销和重做后刷新绘图 ([#7403](https://github.com/dream-num/univer/issues/7403)) ([1988b42](https://github.com/dream-num/univer/commit/1988b427746e6980f13a0939474827005162ea4f))
* **engine-render:** 使用模型权威的幻灯片渲染 ([#7378](https://github.com/dream-num/univer/issues/7378)) ([08887b1](https://github.com/dream-num/univer/commit/08887b1f6c8d97773348dfd976123daa0318a59a))
* **docs-ui:** 在结构块后推进光标 ([#7401](https://github.com/dream-num/univer/issues/7401)) ([05f1813](https://github.com/dream-num/univer/commit/05f18137b4d7719a5aadd809593499da8e5fd4b6))
* **sheets:** 加固行结构更新 ([#7395](https://github.com/dream-num/univer/issues/7395)) ([adaa459](https://github.com/dream-num/univer/commit/adaa459b2a4f1bca0f287a944c55caa559751ba6))
* **engine-render:** 解析有效的组翻转状态 ([#7398](https://github.com/dream-num/univer/issues/7398)) ([6cd8561](https://github.com/dream-num/univer/commit/6cd8561ef76a3c5ac70fdaf388e1412e2cd43eb9))
* **docs:** 规范化嵌入式富文本布局 ([#7396](https://github.com/dream-num/univer/issues/7396)) ([c7f6cd4](https://github.com/dream-num/univer/commit/c7f6cd4b4a1dc4ab0196f6dbd1c9b927ce293ece))
* **ui:** 恢复自定义下拉面板内边距 ([#7397](https://github.com/dream-num/univer/issues/7397)) ([6c4693a](https://github.com/dream-num/univer/commit/6c4693ac3f491b90490f9707003082b754312c91))
* **docs-ui:** 优化段落 T 菜单 ([#7393](https://github.com/dream-num/univer/issues/7393)) ([6104807](https://github.com/dream-num/univer/commit/6104807c82b98bad4396f7927415a36ee7226994))
* **sheets-ui:** 平滑工作表标签滚轮滚动 ([#7390](https://github.com/dream-num/univer/issues/7390)) ([a88c4e2](https://github.com/dream-num/univer/commit/a88c4e239f118567cb1b4fc35e96cb037e041469))
* **docs:** 在布局间保留绘图拖拽位置 ([#7388](https://github.com/dream-num/univer/issues/7388)) ([6dbe0a4](https://github.com/dream-num/univer/commit/6dbe0a4597f2050199293a8b760421b09d58a89d))
* calcAverageFrameTime 移除一个最大值 ([#7382](https://github.com/dream-num/univer/issues/7382)) ([343