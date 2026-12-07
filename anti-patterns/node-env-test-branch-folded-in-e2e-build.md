# 业务校验里用 `NODE_ENV === "test"` 放行夹具，在 E2E 生产构建下被常量折叠

## 现象

在共享域名校验函数里新增严格公开后缀校验（拦截 `s.a.` / `s.a.s` 等带点法人形式与无效后缀）时，因为单测大量使用 RFC 2606 保留域名 `.example`，写了一句：

```ts
function isFixtureHost(host: string) {
  return process.env.NODE_ENV === "test" && host.endsWith(".example");
}
```

全仓 400+ 份 Vitest 单测和集成测试全部通过。推送 PR 后，GitHub CI 上 5 个 Playwright E2E shard（`shard-3 / 5 / 8 / 9 / 17`）同时大面积超时失败，所有弹窗里的「获取报价」按钮全部处于 `disabled` 状态。

检查 `apps/web/.next/static/chunks/` 编译产物，原本的 `!isFixtureHost(host)` 已被打包器常量折叠成 `1`：

```js
if(!t&&o&&1)return"";
```

二次修复时只放行了 `.example` 而把 `.test` 放进排除表，真机跑 `contacts-revamp.spec.ts` 时又暴露出全仓 E2E 种子（`leads-db.ts`）有 135 处使用 `.test` 域名（如 `e2e-co0000.test`）。

## 根因

1. **Vitest 与 E2E 的 `NODE_ENV` 不同**：Vitest 运行在 `NODE_ENV=test`，而贴近生产的 Playwright E2E 跑的是 `next build && next start`，无论客户端还是服务端 `NODE_ENV` 都是 `"production"`。打包器会在编译期直接把 `process.env.NODE_ENV === "test"` 折叠成 `false`。
2. **E2E 构建与生产构建共用同一份客户端 bundle**：CI 的 `Build` 步通常不注入测试期环境变量（如 `LEADS_FIXTURE_ENABLED` 仅在 `next start` 运行期注入），客户端 JS 根本看不到测试开关。
3. **凭印象列测试后缀，未扫全仓 E2E**：只想起 `.example`、没扫 `apps/web/e2e/` 里的 `.test`；同时顺手把 `.inc`、`.ltd` 当法人后缀写进拒绝表，忽略了它们其实是真实 ICANN gTLD（PSL 原文里就有真实 `.ltd` 官网）。

## 正确做法

1. **禁止在通用业务校验函数里按 `NODE_ENV === "test"` 分叉行为**：如果全仓测试与生产构建 E2E 都要通过同一份校验逻辑，规则必须与环境无关。
2. **按语义边界而非环境开关划定后缀集合**：
   - 明确拒绝真正非公网/无效后缀（如 `.invalid`、`.localhost`、`.local`、`.internal`）以及不在 PSL 中的未知后缀（如 `s.a`、`s.a.s`、`b.v`、`p.l.c`、`notarealtld`）；
   - 统一放行全仓 E2E 共用的 RFC 2606 保留测试后缀（`.example`、`.test`，且要求标签完整、拒绝裸后缀与空标签）；
   - 不凭感觉把真实 ICANN gTLD（如 `.inc`、`.ltd`）塞进后缀黑名单。
3. **改公共校验前先扫全仓 E2E 夹具形态**：一行 grep 统计 `apps/web/e2e/` 中实际出现过的所有域名后缀（`.example` / `.test` / `.invalid`），并用真实 `next build && next start` 跑至少 2–3 份核心 Playwright E2E 再推 CI。

## 判据

任何写进 `packages/shared/` 或浏览器代码的校验逻辑里如果出现 `process.env.NODE_ENV === "test"`，视为立即告警：问自己一句「在 `next build && next start` 的 `NODE_ENV=production` 下，这段代码和 E2E 夹具会发生什么？」
