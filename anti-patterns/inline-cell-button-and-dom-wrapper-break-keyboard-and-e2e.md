# 表格单元格内插按钮或加包装层，劫持行回车并击穿 E2E DOM 亲属选择器

## 现象

在一个已有成熟 E2E 套件的后台表格系统里做了两处看似极小的界面微调：
1. 在 5 张业务表的公司名、姓名、邮箱等关键字段旁加了一个悬停显示的行内复制按钮（`<button data-copy-button="">`）；
2. 在共享错误提示条 `InlineError` 的右上角加了一个可关闭按钮（`×`），为了让图标和文字对齐，顺手用一层 `<div className="flex">` 把提示文字包了起来。

本地单测、`tsc`、`eslint` 全部绿灯，但独立只读冷审和全量 CI E2E 接连抓出 3 个实打实的回归：
- **键盘行打开被劫持**：`DataGrid` 原本支持「方向键聚焦到单元格 `<td>` 后按 `Enter` 打开该行详情」。在无交互控件的单元格（例如公司名单元格）里塞进复制 `<button>` 后，聚焦 `<td>` 按 `Enter` 变成了触发复制按钮，不再打开行详情；
- **`xpath=..` 父节点契约断裂**：`InlineError` 给 `data-testid="inline-error-text"` 多包了一层 `<div className="flex">` 后，E2E 里通过 `getByTestId("inline-error-text").locator("xpath=..")` 向上找整张错误卡片再查 `request_id` 与重试按钮的用例全部失败；
- **`a + span` 相邻兄弟契约断裂**：公司名单元格里把复制按钮插在了 `<Link>` 与 `<VerdictBadge>`（`<span>`）之间，立刻击穿 E2E 里依赖 `a + span` 相邻兄弟选择器的视觉/布局断言。

## 根因

1. **表格行级键盘路由依赖「单元格内是否含交互控件」的隐式排除清单**：
   - 通用 `DataGrid` 按 `Enter` 时，通常会先在当前 `<td>` 内查询是否存在主交互控件（例如 `a[href], button:not([role="checkbox"]):not([data-row-handle])`），找到就优先激活该控件，找不到才触发 `onRowOpen`。
   - 新加入的辅助按钮（如快捷复制、拖拽手柄、信息提示触发器）本质是 `<button>`，如果不带专属 `data-*` 属性并显式加入排除列表，就会自动晋升为该单元格的「主控件」，静默夺走 `Enter` 键。
2. **E2E 测试常对共享基础组件存在结构性 DOM 契约**：
   - `xpath=..` 依赖**直接父子层级不变**；
   - `a + span` / `:scope > ...` 依赖**直接相邻顺序与子元素层级不变**。
   - 这些依赖不在组件自己的单测里，也不在 TypeScript 类型里，只在 `e2e/` 目录中，局部改 JSX 结构时极易视而不见。

## 正确做法

1. **表格内非主激活的辅助按钮必须显式声明语义并接入键鼠排除列表**：
   - 给辅助按钮加稳定属性（如 `data-copy-button=""`），并在表格的 `ROW_ENTER_CONTROL`（及单/双击行打开判断）中用 `:not([data-copy-button])` 排除；
   - 同时补两条自动化测试：
     - 焦点在 `<td>` 按 `Enter` → 触发行打开，**不**触发复制按钮；
     - 焦点显式落到复制按钮本身按 `Enter`/`Space` → 触发复制，**不**冒泡触发行打开。
2. **改共享状态组件与核心表格单元格 DOM 前，先搜 `e2e/` 盘点选择器依赖**：
   ```bash
   git grep -n 'inline-error-text\|data-column-id="name"' e2e/
   ```
   - 发现 `xpath=..` 时：**不新增包裹目标节点的中间 `<div>`**，改用外层容器 `relative` + 右上角操作按钮 `absolute right-2 top-2`（给主体留 `pr-*` 右内边距避让），保持目标节点仍是外层卡片的直接子节点；
   - 发现 `a + span` 等相邻兄弟选择器时：**把新增辅助按钮放在末尾**（如 `<Link> → <Badge> → <InlineCopyButton>`），不要插在原有紧邻元素中间。
3. **窄列布局防挤压**：给单元格内联按钮加 `shrink-0`，并确认同容器文本侧有 `min-w-0 truncate`（Flex 子项默认 `min-width: auto`，漏掉 `min-w-0` 会把右侧按钮挤出单元格边界）。

## 判据

- 凡是在 `DataGrid` / 表格单元格内新增 `<button>` 或 `<a>`：必须检查该表格的键盘 `Enter`、点击行选中、点击行打开三条路径是否会命中它，并确认已加入排除选择器且有测试覆盖；
- 凡是修改共享组件（`InlineError`、表格单元格、弹窗头部等）的 DOM 层级或兄弟顺序：提交前必须对 `e2e/` 跑一次对应 `data-testid` / `data-column-id` 的 `git grep`，确认没有击穿 `xpath=..`、`:scope >`、`+` 亲属选择器。

## 相关

- [共用表格只管骨架，单元格散在各页](shared-grid-skeleton-only-cells-per-page.md)
- [假 DOM 漏掉同名的兄弟控件](fake-dom-missing-sibling-controls-hides-name-collision.md)
