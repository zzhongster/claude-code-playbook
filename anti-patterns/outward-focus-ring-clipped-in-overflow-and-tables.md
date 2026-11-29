# 往外偏的焦点轮廓在会裁边的容器和表格里出问题

## 一句话结论

全局 `:focus-visible { outline: 2px solid; outline-offset: 2px }` 在普通按钮上没问题，但落在 `overflow: hidden` 的浮层里的选项上，会被裁掉左右、只露出底下一截，看起来像「选中项下面多了一道线」；落在表格单元格上，会压出表格线、和行高亮的 1px 框叠成两层。**容器会裁边、或元素贴着别的边框时，焦点轮廓改为往里缩（`outline-offset: -2px`），宽度和颜色不变。**

## 场景

- 下拉 / Select / Combobox / 菜单：打开时焦点自动落在已选项上，浮层带 `overflow-hidden` 和圆角。
- 数据表：行有「当前行」样式（整行浅底 + 单元格 border 画的 1px 框），键盘焦点落在某个单元格上。
- 可搜索下拉顶部的搜索框：贴着浮层上沿。

## 详细说明

用户在 staging 上指出的三个症状，原因都是同一个：

| 症状 | 实测 |
|---|---|
| 下拉选中项下面多一道橙线 | 选项 `outline: 2px; outline-offset: 2px`，浮层 `overflow-hidden` 裁掉左右和上方，只剩底边那段露在下一项上 |
| 表格当前行的框「超出表格线」 | 单元格 border 画的 1px 当前行框是对的；名字格的焦点轮廓往外 2px，压过表格线，形成第二层框 |
| 可搜索下拉的搜索框框被切 | 搜索 input 贴着浮层上沿，外侧轮廓上边被裁 |

定位方法：在页面里把焦点真的放到元素上（点击或 Tab，`element.focus()` 不会触发 `:focus-visible`），读 `document.activeElement` 的 `outlineOffset`、祖先链上谁有 `overflow: hidden`、单元格的 `border`/`box-shadow`。

改法（本项目只在新皮肤下改，另外几套皮肤保持原样，全部走 CSS 变量）：

- 浮层里的选项、表格的焦点单元格：`outline-offset: -2px`。
- 浮层顶部的搜索框：不画轮廓，下方分隔线聚焦时变 2px 焦点色（用 `border`，Windows 高对比模式下仍可见；规格禁止用 `box-shadow` 模拟焦点环）。
- 选项更进一步：不画轮廓，用底色区分「键盘当前项 / 已选中项 / 两者重合」三态——但要实算三态之间的对比度。第一版深色模式下「键盘当前项」底色与周围只有约 1.01:1，又返工了一批。

## 适用范围

- 适用于：自定义了全局 `:focus-visible` 往外偏移的设计系统；有圆角 + `overflow-hidden` 的浮层；用 border 画行高亮的表格。
- 不适用于：用浏览器默认焦点样式、或焦点轮廓本来就往里画的组件库。

## 相关

- [设计对比稿漏画规格强制的焦点环](design-mock-omits-spec-forced-focus-ring.md)
- [两条响应式规则特异性不一致](dual-track-responsive-specificity-mismatch.md)
