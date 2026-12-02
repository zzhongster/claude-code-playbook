# 反模式：把 Radix Tooltip 的 `onOpenChange(false)` 接到键盘聚焦关闭，Tab 滚屏瞬间秒关提示

## 一句话结论

Radix `@radix-ui/react-tooltip` 在 `TooltipContentImpl` 里挂了 `window` 捕获阶段的 `scroll` 监听，只要包含触发器的滚动容器发生滚动，就会立刻回调 `onClose()` → `onOpenChange(false)`。把键盘聚焦态提示的「已关闭」状态（如 `setDismissedOnFocus(true)`）绑到 `onOpenChange(false)`，会导致用户按 `Tab` 聚焦首屏下方元素时，浏览器自动 `scrollIntoView` 的那一帧就把刚打开的提示永久杀掉——**单测全绿、首屏内用例全绿，只有首屏外真浏览器 `Tab` 路径必红**。

## 场景

DataGrid / 表格采用 roving tabindex，单元格（`<td>`）持有键盘焦点，单元格内有多段截断文本（例如名称 + 副标题），为避免双开 Tooltip 而在父层渲染一个受控 `<Tooltip open={showFocusTooltip} ...>`，同时希望支持按 `Escape` 收起并保留格焦点。

## 踩坑经历（2026-12-02，touch2-engine PR #3533）

1. 为解决名称和副标题同时截断时双开 Tooltip 的问题，在 `NameCellView` 抽出受控组件 `NameCellFocusTooltip`。
2. 冷审指出「聚焦格后鼠标移到另一行 hover 时，原合并提示缺少 `onOpenChange` 不会随 Radix 关闭」，于是补了 `onOpenChange={(next) => { if (!next) onDismiss(); }}`，`onDismiss` 将 `dismissedOnFocus` 置为 `true`（直到失焦才复位）。
3. 静态源码单测（20 文件 160 条）全部通过；`lists-view-modes.spec.ts` 里先 `Tab` 到第 1 行、再 `ArrowDown` 到第 2 行的用例也全绿。
4. 推上 CI 跑 20 路 Playwright e2e 后，19 路全绿，唯独 `e2e-shard (12)` 里 `lists-home.spec.ts:254`（历史名单表格在首屏 hero 搜索框下方）在 `Tab` 聚焦单元格后断言 `getByRole('tooltip')` 稳定报 `Expected: 1, Received: 0`。

## 根因

翻看锁定版本 `@radix-ui/react-tooltip/dist/index.mjs` 的 `TooltipContentImpl`：

```js
React.useEffect(() => {
  if (context.trigger) {
    const handleScroll = (event) => {
      if (event.target instanceof Node && event.target.contains(context.trigger)) {
        onClose();
      }
    };
    window.addEventListener("scroll", handleScroll, { capture: true });
    return () => window.removeEventListener("scroll", handleScroll, { capture: true });
  }
}, [context.trigger, onClose]);
```

当 `Tab` 把焦点移入首屏下方的 `<td>` 时，浏览器自动滚动页面把单元格滚进视口，`window` 捕获阶段触发 `scroll` → `handleScroll` 判定触发器在滚动节点内 → 调用 `onClose()` → 触发 `onOpenChange(false)` → 业务代码把它当成「用户主动关掉了提示」写进 `dismissedOnFocus = true`，此后焦点一直停在该格，提示再也不出现。

而 `lists-view-modes.spec.ts` 之所以侥幸通过，是因为它先 `Tab` 到第 1 行（顺带把表滚进视口），再按 `ArrowDown` 移到第 2 行——第 2 行不再触发滚动，于是没撞上 `handleScroll`。

## 修复 / 正确做法

1. **受控键盘聚焦提示只由 `onEscapeKeyDown` 写入 `dismissedOnFocus`**，不要把 `onOpenChange(false)` 接到 `dismiss`：
   ```tsx
   // ✅ 正确：与 TruncatedText 保持一致，只有 Escape 才置 dismissedOnFocus
   <Tooltip open content={content} onEscapeKeyDown={onDismiss}>
     <span aria-hidden="true" className="pointer-events-none absolute inset-0" />
   </Tooltip>
   ```
   （`TruncatedText` 本身也是 `open={triggerOpen || openOnFocus}`、`onOpenChange={setTriggerOpen}`、`onEscapeKeyDown={dismissOnEscape}`——`onOpenChange` 只管 hover 状态，从不改写 `dismissedOnFocus`。）
2. **补带滚屏的真浏览器 e2e 用例**：测键盘聚焦 Tooltip 时，确保目标单元格初始位于首屏下方（经 `Tab` 触发真实 `scrollIntoView`），不能只在已在视口内的行上测。
3. **顺带记录同场暴露的另一条 Playwright 竞态**：鼠标从一个 Radix Tooltip 移到相邻另一个 Tooltip 时，旧 Tooltip 切换为 `data-state="closed"` 并执行淡出动画（约 150ms），期间 DOM 里短暂同时存在两个 `role="tooltip"`（一关一开），裸用 `page.getByRole("tooltip")` 会撞 strict mode 报错；断言当前开启的提示应限定 `[role="tooltip"]:not([data-state="closed"])`，断言彻底关闭再检查 `page.getByRole("tooltip")` 归零。

## 反模式信号

- 把 `onOpenChange(false)` 直接当成「用户按 Esc / 主动关闭」的等价信号，写进必须失焦才复位的状态
- 用静态源码正则单测替代真浏览器滚屏键盘路径验证 Radix 浮层交互
- 在相邻 Tooltip 快速切换时用无状态过滤的 `getByRole("tooltip")` 做 strict 断言

## 适用范围

- **适用于**：所有基于 `@radix-ui/react-tooltip` 的受控键盘聚焦提示（尤其是 DataGrid / 长列表首屏外单元格）
- **不适用于**：纯 hover 非受控 Tooltip（滚屏时自动收起本来就是 hover 的期望行为）

## 相关

- 项目源：`touch2-engine`，PR #3533（提交 `78e0558d`），会话归档 `docs/sessions/1202-tou1376-list-name-query.md`
