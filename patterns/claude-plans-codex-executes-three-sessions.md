# Claude 定方案，Codex 执行：开发、冷审、测试分三个会话

## 一句话结论

方案在 Claude 里和人讨论清楚；执行一律交给 Codex，并且拆成**开发、冷审、测试三个互不相通的会话**，跑在另外的执行机上。Claude 只做协调和验收。只有人明确说「在本机跑」时才在本机执行。

## 场景

- 协调机（跑 Claude 的那台）负载常年偏高，另有一两台执行机可用；
- 一刀改动有一定体量，需要独立的冷审和测试，而不是写的人自己说「好了」；
- 人希望把讨论方案和动手执行分开：方案阶段要来回问答，执行阶段要的是不打扰、可并行。

## 分工

| 角色 | 谁做 | 沙箱 | 能动什么 | 交出什么 |
|---|---|---|---|---|
| 方案 | Claude 和人 | — | 不动代码 | 写成派单文件的需求、成因、范围、交回格式 |
| 开发 | Codex 会话 A | `workspace-write` | 只改功能代码和单测，不提交 | 改动 + 原始命令输出 |
| 冷审 | Codex 会话 B（**新会话，不续接 A**） | `read-only` | 什么都不改 | 发现清单（文件:行、复现、严重度）+ 需求逐条对照 |
| 测试 | Codex 会话 C | `workspace-write` | **只许写测试文件**，发现 bug 写成失败用例，不修 | 用例清单 + 运行命令 |
| 协调与验收 | Claude | — | 提交、推送、建 PR | 亲跑测试的原始输出、真界面截图 |

## 配方

1. **方案先定，再派**。Claude 先把成因落到具体代码行，再写派单；拿不准的问人，不把猜测写进派单（见下面「实例」里 advisor 拦下的那一次）。
2. **每个会话一个 worktree**。开发在执行机甲的 `wt<卡号>`；冷审和测试在执行机乙各自建 worktree。三者之间**只靠提交传东西**：开发跑完，Claude ssh 上去 `git add -A && git commit`（Codex 在 linked worktree 里提交不了），把分支推给执行机乙的裸仓，冷审和测试从这个提交检出。
3. **冷审和测试并行**，都读同一份需求原文（派单复制进 worktree 的 `.review/`），不读开发会话的报告——读了就不冷了。
4. **测试命令由 Claude 亲手跑**：ssh 到执行机，跑单测、类型检查、lint、e2e，看原始输出与 passed/skipped 计数。Codex 报的「通过」不算数（沙箱连不上数据库、跑不了浏览器，常见「整片 skipped 照报通过」）。
5. **红项回开发会话**：用 `codex exec resume <开发 thread_id>` 续接修复；修完重新提交快照，冷审开**新**只读会话做定向复核（只给上一轮红项 + 修订 diff），测试重跑，直到零红。
6. **人中途追加需求**：写成第二份派单，挂一个脚本等第一轮 `DONE` 出现后自动 `resume` 同一个开发会话，不打断正在跑的那一轮。
7. **最后一道是真界面**：Claude 在真页面上逐条验并截图给人，再建 PR。

## 为什么要三个会话而不是一个

- 冷审续接开发会话 = 带着作者的上下文和盲区去审，等于自审（见 [fresh-context-cold-review-before-pr](fresh-context-cold-review-before-pr.md)）；
- 测试位不许改功能代码，才不会出现「为了让测试过而改功能」或「为了让功能过而改测试」；
- 三个会话不共用 worktree，避免一个会话的未提交改动被另一个读到或覆盖（同一棵树并行写，在本仓撞过两次，见 cold-review-needs-own-worktree 的教训）。

## 实例（2026-11-28，一个 Next.js monorepo 的表格基础组件）

- 人在界面上列了 9 条 Grid 问题，又追加 9 项能力。Claude 先读代码定位成因（排序回骨架是 `loading` 一刀切、滚轮跳回是 effect 依赖了每次渲染都变的 `props`、拖一列全变是 `width:100%` 按比例摊余量……），写成派单；
- advisor 在派之前指出 3 条成因还没落到代码行、其中 2 条修改点不在组件目录里，补读之后才派——**方案阶段在 Claude 里多花的几次读，省掉的是执行机上一整轮跑偏**；
- 开发派到负载较轻的 mini，第二轮需求用「等 DONE 后自动 resume」挂上；冷审与测试排在另一台 air。

⚠️ 截至写这条时，这一刀的冷审与测试轮还没跑完（执行机队列的三会话做法 1129 已落地，见 [claude-drives-codex-cli](claude-drives-codex-cli.md)「执行机上的派活队列」），**本 pattern 的效果数据待补**：零红所需轮数、冷审与测试各抓到几条真问题，跑完后回来填。

## 适用范围

- 适用：有可用执行机、装了 codex CLI；改动需要独立审查与测试；
- 不适用：一两行的小改（派单成本高于改动本身）、只能在协调机上验证的活（依赖本机独有的服务或凭据）——这类按人的明确要求在本机做；
- 人明确说「在本机跑」时照办，不再派。

## 相关

- [claude-drives-codex-cli](claude-drives-codex-cli.md)：`codex exec` 的命令配方、包装脚本与坑
- [fresh-context-cold-review-before-pr](fresh-context-cold-review-before-pr.md)
- [../anti-patterns/compaction-drops-dispatch-convention.md](../anti-patterns/compaction-drops-dispatch-convention.md)：压缩上下文后丢掉派活约定
