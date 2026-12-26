# Tailwind v3 静默丢弃 Tailwind v4 新增变体（如 `pointer-coarse:`）

## 现象

为了让桌面端「悬停显示」的行内操作按钮（例如单元格快捷复制按钮）在触屏设备上也能直接看到，组件中写了类似下面的样式：

```tsx
className="opacity-0 group-hover/cell:opacity-100 focus-visible:opacity-100 max-md:opacity-100 pointer-coarse:opacity-100"
```

提交前 `typecheck`、`eslint`、`vitest`、`next build` 全部通过，桌面浏览器鼠标悬停正常、手机窄屏（`< 768px`，命中 `max-md:`）也正常。但独立冷审对照依赖版本后发现：**这条 `pointer-coarse:opacity-100` 在最终编译出的 CSS 里根本不存在**——在 `>= 768px` 的触屏平板（如 iPad 横屏、触屏笔记本平板模式）上，既没有鼠标 hover 又未命中 `max-md:`，按钮永久停留在 `opacity-0`、完全不可见。

更具迷惑性的是，这个类名往往是直接从仓库里**已有组件**抄过来的：前人早就写过 `pointer-coarse:`，但因为没人拿平板真机测过，它一直在项目里静默失效、并继续被后续代码当成「已验证惯用法」复制传播。

## 根因

1. **`pointer-coarse:` / `pointer-fine:` / `any-pointer-coarse:` 是 Tailwind CSS v4 新增的内置变体**，Tailwind v3（本例为 `tailwindcss@3.4.19`）并未内置，除非在 `tailwind.config.*` 中通过插件手工 `addVariant`。
2. **Tailwind v3 对未知变体默认静默忽略，不报任何警告或编译错误**：整条带有未知变体的 class 会被扫描器丢弃，既不会打断构建，也不会在单元测试（JSDOM 只比字符串 `className`）里暴露。
3. **跨断点遮蔽**：因为同时写了 `max-md:opacity-100`，手机端调试时看不出异常，漏洞被收窄到「大屏 + 粗指针/无悬停设备」这一狭窄象限，长期潜伏。

## 正确做法

1. **在 Tailwind v3 仓库中写媒体特征变体，一律使用标准任意变体语法**：
   ```tsx
   // ✅ Tailwind v3 原生支持，且同时覆盖「粗指针」与「无悬停设备」
   className="opacity-0 group-hover/cell:opacity-100 focus-visible:opacity-100 [@media(pointer:coarse)]:opacity-100 [@media(hover:none)]:opacity-100"
   ```
2. **用构建产物验证，不凭源码字符串或已有代码背书**：
   - 新增或复用非高频 Tailwind 变体（尤其是 v3/v4 容易混淆的 `pointer-*`、`not-*`、`in-*`、`starting:`、`inert:` 等）前，先核 `package.json` / `pnpm-workspace.yaml` 里的 `tailwindcss` 大版本及 `tailwind.config.*` 的自定义插件；
   - 直接用 Tailwind CLI 或检查 `.next/static/css/*.css` 产物，确认目标 `@media (pointer: coarse)` 规则真的产出：
     ```bash
     grep -E '@media\s*\(pointer:\s*coarse\)' .next/static/css/*.css
     ```
3. **如果仓库里已有同款静默失效写法，顺手全局 grep 盘点**：不要直接把存量代码里的 class 当成「本仓支持该语法」的证据。

## 判据

- 看到 `tailwindcss` 锁定在 `3.x` 的项目里出现 `pointer-coarse:`、`pointer-fine:`、`not-`、`starting:` 等 v4 变体，且 `tailwind.config.*` 未显式注册对应 `addVariant` → 立即判定为**静默死样式**；
- 验收响应式/设备能力类样式时，单测断言 `className` 字符串不作数，必须以**编译产物 CSS 存在对应 `@media` 规则**为准。

## 相关

- [未定义的 CSS 变量让整条声明作废](undefined-css-var-kills-declaration.md)
- [整份样式表失效却因页面内容太少而藏久](dead-stylesheet-hidden-by-thin-page.md)
