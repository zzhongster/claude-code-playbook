# Claude Code Playbook

用 Claude Code 编程的工程实践手册。不是功能列表，不是 tips 汇总，而是**经过实战验证、带数据、可复用的工程决策**。

## 为什么做这个

市面上的 Claude Code 资源多是功能罗列型（命令大全、awesome 清单）。但真正影响效率的不是知道多少命令，而是**工程决策**——什么时候用子 Agent、什么时候单对话、怎么写 prompt 让 LLM 不偷懒。

这些决策需要实战验证，需要数据支撑，需要踩过坑才能总结出来。

## 内容结构

```
claude-code-playbook/
├── foundations/       ← 基础共识（官方 + 社区公认的实践）
├── patterns/          ← 工程模式（经过验证的做法）
├── anti-patterns/     ← 反模式（踩过的坑）
├── experiments/       ← 对比实验（带数据的验证）
└── templates/         ← 可复用模板
```

### Foundations — 基础共识

| 文档 | 主题 |
|------|------|
| [CLAUDE.md 写法](foundations/01-claude-md.md) | 项目入口文件的最佳实践 |
| [先规划再写码](foundations/02-plan-before-code.md) | Plan Mode 的正确用法 |
| [给验证手段](foundations/03-verification.md) | 测试、截图、lint — Claude 能自我验证才能自主工作 |
| [上下文管理](foundations/04-context-management.md) | 窗口有限，如何高效利用 |
| [Hooks 做确定性保障](foundations/05-hooks-and-guards.md) | CLAUDE.md 是建议，Hooks 是强制 |
| [并行工作流](foundations/06-parallel-workflows.md) | 子 Agent、worktree、batch 的选择 |

### Patterns — 工程模式
| [批量抓关键人邮箱的 6 步省钱多后缀漏斗（2 点验证先于 10 点库查）](patterns/cost-first-multi-suffix-email-funnel.md) | 批量出海外买家报告不直接全员调 10 点 `get_contact_emails`：先收集官网/集团/子品牌多后缀池，按后缀独立发 1 条随机 Catch-All 探针（2 点/后缀），非 Catch-All 后缀走 Wave A/B/C 渐进 2 点 `verify_email`（命中即停、单人封顶 6 点）；0/N 全灭时用 2 人锚点揪出 SMTP 假阴性（如 `dunelm.com`）与区域非标命名（泰语 `first.last3@`、日语罗马音 `first-last@`），仅核心 P1/P2 走 10 点兜底并过滤前任雇主域。30 家 18 国 628 人实测省 60.3% 邮箱积分（2,494 vs 6,280 点，6.8 点/Verify 邮箱） |
| [AI 参考译文编辑态展示、起草态结构化隔离与严格 SSE 能力头兼容](patterns/ai-display-translation-structural-isolation-at-drafting.md) | 靠正则永远挡不住 AI 参考译文的微妙漂移（`5 days→5 周`、`subject to approval→不经过任何审批`、`45.5 days` 尾部误命中 `5 days`）。解法是读面结构化隔离：译文标 `inferred: true` 并保留原文 `source_refs`，编辑态展示中英对照，起草读面自动把所有未手改双语字段收敛回引文核验过的原文（无依据则省略）。配合 `draft.claims` 进 ETag 防跨标签页覆盖丢出处，以及用显式能力头门控 `.strict()` SSE 终帧新字段兼容滚动发布 |
| [静态官网直连快路径 + 付费抓取降级：SSRF 错误分流与按需站点地图](patterns/ssrf-safe-fast-fetch-before-paid-scraper.md) | 复用全仓唯一 SSRF 出站口先走零依赖静态直连（线性 HTML→Markdown + 编码自解码 + 软 200 WAF/SPA 检测），按错误 `reason` 白名单分流——5 类安全阻断一律重抛绝不交给外部代理，5 类传输/超时/WAF 平滑回退付费抓取；调度侧先用首页导航零延迟挑页、槽位齐直接跳过 `mapSite`、海外源站超时设 6s 防临界回落。实测 5 页提取从 30.0s 压至 5.3s（5.7×），纯英文静态站 3 页直抓 5.3s |
| [在 Linux KVM 宿主机上增设独立 Codex 执行位 VM](patterns/linux-vm-codex-exec-slot.md) | 借 CI 宿主机扩 Codex 执行位，用独立 Ubuntu 24.04 KVM VM + `cpu_shares=256` 隔离内存与算力、不减 CI 台数。避开两坑：Ubuntu 24.04 AppArmor `unprivileged_userns` 会让 `bwrap` 沙箱静默失败而 `codex exec` 照样退 0，用精准 `/etc/apparmor.d/codex-bwrap` 放行并用真实文件落盘验过；新号未开设备码登录时用 `ssh -L 1455` + 系统浏览器 OAuth 回调一步落盘 |
| [接第三方 API 解析器前，先只读采样一条真实返回](patterns/sample-live-third-party-payload-before-writing-parser.md) | 对接外部搜索/富化 API 时，靠文档或同类供应商经验盲写解析器与 mock fixture，哪怕 876 条单测与 36 项 CI 全绿，staging 仍可能返回 0 条。先用 5 秒只读探针采样真实 payload（看清纯人名 `title`、长 `## About` 截断 `## Experience`、`auto` 无引号召回、`static.licdn.com` 占位图），脱敏后做成虚构夹具，1 张 PR 落地即 4 秒出 5 位真人 |
| [批量出多语言文档：在排版层唯一出口做翻译映射](patterns/translate-documents-at-render-chokepoint.md) | 脚本生成的文档要出另一种语言，不重写脚本、不翻成品：在所有文字必经的函数里加钩子，收集模式导出字符串，替换模式按 `{原文: 译文}` 映射。数字、引用编号、版式沿用原脚本，风险收窄成校验一张表。校验重点是 `亿/万` 换算（错一位数读起来依然通顺）。8 份报告 + 1 份 Excel、3,044 条、5 路子代理实测；映射全过后仍要看版面（分段粘连、窄列断词、字体回退）。仅一个项目验证 |
| [CI 按读依赖图选测](patterns/ci-test-selection-by-traced-read-map.md) | 非代码文件改动只跑**追踪到读过它的测试**：pytest 插件包 `io.open`，覆盖运行期、模块导入期、Python 子进程，另记全局读取；每块区域先清空全量重跑，证明「失败 ⊆ 读取方」才启用。只信修改不信增删改名，依赖图生成后读取方代码或 conftest 变了就退回路径规则。改一个剧本从 15 任务约 178 机器分钟降到 1 任务 47 秒；拆前先拿 CI 日志分「装依赖/收集/跑测试」三段、用真实分组函数复算——差点按错误分析把不到 1 分钟的测试拆成 4 个新分片 |
| [token 换值的布局不变性取证：同 DOM 注入旧值比盒子](patterns/token-swap-layout-invariance-by-injecting-old-values.md) | 85 个颜色 token 换代，要证「只改颜色不改布局」：同一份 DOM 先测新值、注入旧颜色变量再测，逐元素比 `getBoundingClientRect`，3 页 × 亮暗约 3,700 元素 0 差异。让 0 可信要五件事：冻结计时器、主题走页面自己的机制并核实（走查页挂载时强制亮色，「暗色」组曾恒为 0）、停掉带 `!important` 的动画、先自比、探针选亮暗新旧四值都不同的变量；测量页冻结时钟后截图会卡死，截图另开页 |
| [并行联网调研子代理分章增量落盘](patterns/parallel-research-subagents-incremental-sections.md) | 法规/认证/市场/客户 4 路子代理每完成一节就追加写文件，主线程 `grep '^## '` 看进度、`sed -n` 按段取读；4 路 11–25 分钟全部跑完，上次单路憋到成稿才写的在 600s 无进度处被杀。prompt 把"先核实用户前提"列首项，推翻了"北斗制裁名单"这个不存在的前提；子代理摘要里的计数（80→实为 68）要回文件复算 |
| [模糊名聚合对手方要剔掉 X 自己](patterns/self-match-exclusion-in-counterparty-aggregation.md) | 模糊匹配把关联公司收进来后，X 自己成了 X 的头号供应商（30.6%）；修在"谁被算进来了"不在"从哪个方向算"：剔同集团行、单列不丢，卡面三条按方向切的候选全否 |
| [盘点并行 AI 会话的孤悬分支](patterns/auditing-stray-branches-from-parallel-ai-sessions.md) | `git cherry` 判补丁等价、`merge-tree --write-tree` 干跑冲突、`merge-base --is-ancestor` 核祖先——三条只读命令把 5 条领先分支分成"删/已重写合入/真孤悬"，捞出一条做完 3 天没人知道的修复 |
| [OSMD 手机排版：隐藏钢琴声部 + 两遍排版限行](patterns/osmd-mobile-vocal-only-two-pass-line-cap.md) | 375px 上钢琴大谱表把每行撑成 1 小节；隐藏非主声部是主收益、缩放是次收益；等宽会叠歌词、强制每行 3 会出孤行，两遍排版拆行注入换行永远 ≤3 且不孤行 |
| [worktree 会话沙盒按 git 字样拦命令](patterns/worktree-session-sandbox-git-keyword-workaround.md) | `rsync --filter=':- .gitignore'`、for 循环、`. .env`、多 heredoc、`git add && git commit -F -` 都会被拒，而单条 git 命令与单个 heredoc 放行；把复杂度（命令本身或它的长参数）挪进文件，命令串只剩一个动词 |
| [rsync 部署排除规则读 .gitignore + itemize 干跑](patterns/rsync-deploy-exclude-from-gitignore-with-itemized-dry-run.md) | 手写 exclude 两天漏三项、三次删远端文件；`--filter=':- .gitignore'` 排除即保护，干跑只看 `deleting` 与 `<f.s` 两类行 |
| [savepoint 内 get-or-create](patterns/savepoint-get-or-create.md) | 先查→没有就在 savepoint 里插并 flush→撞唯一索引回滚 savepoint 再查取已存在行；外层长事务不受影响，并发插同一条从"多一行地雷"变成"拿到同一行" |
| [进程级浏览器池](patterns/process-level-browser-pool.md) | 长驻进程里 Playwright 只起一个 chromium，业务借 context、信号量限并发、finally 带超时关；断连自动重启，启动清孤儿，健康接口暴露 chrome_procs |

| 文档 | 核心结论 |
|------|---------|
| [Prompt > 模型 > 架构](patterns/prompt-over-model.md) | 同一模型优化 prompt 的效果 > 换更贵的模型 |
| [单对话 vs 多 Worker](patterns/single-conv-vs-multi-worker.md) | 需要全局意识的任务用单对话，独立任务才拆 |
| [四阶段搜索工作流](patterns/four-stage-search.md) | 广搜→追线索→覆盖检查→输出 |
| [SSH config 当全局机器别名层](patterns/ssh-config-as-global-host-alias.md) | 把 user/IP/key 沉淀到 `~/.ssh/config`，项目和 AI 会话只引用别名 |
| [飞书 vs 企微 机器人推文件选型](patterns/feishu-vs-wecom-bot-file-push.md) | 只推用企微群机器人最省事；私聊/双向/动态IP 用飞书更灵活 |
| [浏览器内无副作用验证](patterns/in-browser-side-effect-free-verification.md) | monkeypatch `fetch`/`Blob` 验离线分支和下载内容，不真断网、不落盘 |
| [openpyxl 填模板保图保格式](patterns/openpyxl-fill-xlsx-template-preserve-images.md) | load→只改单元格→save，无损保留二维码/合并格/字体，别重建 xlsx |
| [微信公众号文章抓取](patterns/wechat-mp-article-scrape-via-micromessenger-ua.md) | curl 带微信 iPhone UA 绕过"环境异常"反爬，bs4 取 js_content |
| [CLAUDE.md 文件夹收件箱](patterns/claude-md-folder-inbox.md) | 给杂物文件夹配 CLAUDE.md 固化分类/命名/解析规则，丢文件即自动归档 |
| [整分支终审抓涌现缺陷](patterns/whole-branch-review-catches-emergent-defects.md) | per-task 评审看不到跨任务/规模涌现缺陷，合并前必做「整分支+最强模型」终审 |
| [反爬 PDF 本地 OCR 修复](patterns/anti-scrape-pdf-local-ocr-repair.md) | 显示正常复制乱码=字体混淆；PDFKit 3x 渲染+Vision OCR 零成本认回，"的"字频<1.5% 判乱码 |
| [证据-结论分离抽取架构](patterns/evidence-conclusion-separation-for-llm-extraction.md) | LLM 只抽证据（引句+出处），矛盾走裁决层，合成纯脚本重放——可溯源、可增量、便宜模型可用 |
| [配置层确认 ≠ 端到端验证](patterns/split-config-check-from-e2e-verification.md) | 回读配置值只证明"写对了"不证明"生效了"；验收拆两条，端到端那条若依赖别人就别挂自己卡上 |
| [锁死依赖的升级评估探针法](patterns/locked-dependency-upgrade-probe.md) | 隔离 venv 零改动跑全量测试+新旧报文 diff+客户端矩阵,实测替代 changelog 阅读;评估 spike 与 TDD 实施分两段 |
| [人类可读文案就是 API](patterns/user-facing-copy-is-machine-contract.md) | 下游一旦用文案前缀做重试/熔断/计费判断，「给人看的提示语」就变成机器契约，改措辞=改 API 签名；识别后三件事：测试逐字钉死、写进项目红线文档、承诺变更前知会下游 |

### Anti-patterns — 反模式
| [Tailwind v3 静默丢弃 Tailwind v4 新增变体（如 `pointer-coarse:`）](anti-patterns/tailwind-v3-silently-drops-v4-variants.md) | 在 Tailwind v3（3.4.19）仓内照抄存量写法用了 v4 的 `pointer-coarse:opacity-100`，编译零报错静默丢弃；桌面 hover 与手机 `max-md:` 都正常，唯独 ≥768px 触屏平板上按钮永久 `opacity-0`。v3 写媒体特征变体必须用 `[@media(pointer:coarse)]:` + `[@media(hover:none)]:`，并用编译产物 CSS 实核 `@media` 规则确实产出 |
| [表格单元格内插按钮或加包装层，劫持行回车并击穿 E2E DOM 亲属选择器](anti-patterns/inline-cell-button-and-dom-wrapper-break-keyboard-and-e2e.md) | 在表格单元格加悬停复制按钮、在共享错误条加关闭按钮，单测/tsc/eslint 全绿却连踩三坑：`<button>` 被 `DataGrid` 的 `ROW_ENTER_CONTROL` 当成主控件劫持 `Enter` 打开行；多包一层 flex `<div>` 击穿 E2E `xpath=..`；插在 `<Link>` 与 `<Badge>` 之间击穿 `a + span`。辅助按钮必须带 `data-*` 进排除列表，改共享组件 DOM 前先 grep `e2e/`，优先外层 `relative`+`absolute` 和末尾追加 |
| [主进程多线程并发跑 WeasyPrint + 仅靠 `RLIMIT_CORE=0` 防 Linux core dump 卡死](anti-patterns/in-process-weasyprint-and-linux-pipe-core-dump.md) | WeasyPrint 底层 Pango/Cairo/Fontconfig 非线程安全，在 Uvicorn 主进程里 `asyncio.to_thread` 无锁并发两天连崩 2 次（`free(): invalid pointer` / `libcrypto.so.3` `SIGSEGV`），且 Linux 管道式 `core_pattern`（ABRT）忽略 `RLIMIT_CORE=0`，单次崩溃僵持 66–97 秒写无用 core dump。根治：独立短命脚本子进程 + `PR_SET_DUMPABLE=0` + 专用有界线程池（`max(8, concurrency*4)`）与 `_RENDER_SLOTS` 串行闸门 + 渲染前 `rollback()` 释放事务 + 子进程 `TMPDIR` 锁进父临时目录防字体泄漏 + `stdout=DEVNULL`/有界 `stderr` 文件先判退出码再容错解码脱敏；并提醒 `ulimits.core=0` 须重建容器才生效 |
| [跨成员不可见唯一约束冲突被静默吞成上游不可用](anti-patterns/invisible-unique-conflict-masked-as-provider-unavailable.md) | 客户表「全租户唯一索引 + 按成员 `owner_id` 行隔离」错位，成员 B 走独立找关键人撞上成员 A 的不可见客户时，`not_found` → `CustomerImportVisibilityError` 被静默吞成 `failed`（0 日志）并伪装成前端 `provider_unavailable`。解法：显式指定客户仍严拒，独立入口撞单降级为本人可见 `unassigned` 交付（`customerId: null`）+ 冲突邮箱置空严限 `customerId === null` 保既有回滚契约 + 去重查询合并本人同域未关联联系人防交接后二次扣费 + 补脱敏结构化日志 |
| [JS 正则 `\b` 词边界在非 ASCII 变音字母上静默失效](anti-patterns/js-word-boundary-fails-non-ascii-accented-words.md) | ECMAScript 哪怕加 `/u` 标志，`\w` 仍只认 ASCII，`á/é/ç/ã/ü/ß` 全被当成 `\W`：葡/西/法/德多语种职位匹配在变音字母处既会静默漏召回，又会把词干劈开触发短缩写（`pr/ir/hr`）误命中。统一改为 `(?<![\p{L}\p{N}])...(?![\p{L}\p{N}])`（配合 `/u`），并补变音词首/词尾/邻接缩写三类单测反例 |
| [用整行共享 updated_at 当子域业务 CAS 条件](anti-patterns/shared-updated-at-as-business-cas.md) | 异步 12 秒外部探测写回用整行 `updated_at` 做 CAS，单测/CI/e2e 全绿，staging 真机却因后台每 2 分钟收件轮询推进 `inbound_last_uid` 顺手刷了 `updated_at` 而静默 `updated: false` 丢弃结果。解法：CAS 下沉到子域专属列（`last_health_check_at`）+ `GREATEST(..., col + 1us)` 单调微秒推进 + `(col AT TIME ZONE 'UTC')::text \|\| '+00'` 跨时区无损快照（避开 `to_char` `SS.US` 触发域名误报），并补真库交错测试 |
| [多语种通用 Prompt 写死单一语种词例导致跨语种污染](anti-patterns/multilingual-prompt-example-leakage.md) | 在 9 语种共用 `SYSTEM_TEMPLATE` 里写 `(French: échanger)` 修法语词误用，49 条 `gpt-5.4-mini` 实测德语样本蹦出法语 `échanger`；轻量模型把括号外语示例当推荐词表跨语种抄。共用模板只写语言无关原则，单语种词例下沉到按 `send_language` 门控的校验器反馈 |
| [ssh 远程调用 codex exec 未闭合 stdin 导致静默挂起](anti-patterns/ssh-codex-exec-stdin-hang.md) | `ssh host 'codex exec ... "$(cat PROMPT.md)"'` 通道非 TTY 且未关 stdin，日志卡在 `Reading additional input from stdin...` 静默挂起，展开长 prompt 还会撞英文撇号引号错；另 `codex exec resume` 默认退回 `sandbox: read-only` 导致补丁无法落盘。一律用 `ssh -n` + 远端文件 `- < PROMPT.md` 重定向，写文件显式走 `codex exec -s workspace-write` |
| [设计对比稿漏画规格强制的焦点环](anti-patterns/design-mock-omits-spec-forced-focus-ring.md) | 「改后」对比稿只画了想要的一圈细线，漏了规格强制的 `:focus-visible` 外侧 2px 轮廓；文本框被鼠标点中也命中 `:focus-visible`，上线即两圈，多返工两批。对比稿先把规格强制的交互层画进去，再画想加的效果；收口写法：轮廓 `outline-offset: -1px` 压边、聚焦边框透明 |
| [往外偏的焦点轮廓在会裁边的容器和表格里出问题](anti-patterns/outward-focus-ring-clipped-in-overflow-and-tables.md) | `outline-offset: 2px` 在 `overflow-hidden` 浮层里被裁成「选中项下面一道线」、在表格焦点格上压出表格线与行高亮叠成两层、贴上沿的搜索框被切。改 `-2px` 往里缩；浮层选项改用底色分三态时要实算对比度（深色首版 1.01:1 又返工一批） |
| [管道喂命令改网络设备配置](anti-patterns/piped-cli-script-for-network-device-changes.md) | `{echo; sleep} | ssh -tt` 看不到返回：`Error:` 后照跑、预埋的 `y` 替你确认了没预料到的「删除地址池」、输错一次密码整批命令被吞。华为 S300 扩 DHCP 时旧接口池被删、新全局池为空。只读巡检可用管道，变更改为分步粘贴 + `read_terminal` 核对或 expect 逐条匹配；附代理 TUN 让端口扫描「全开」的误判 |
| [YTD 年化 + 未穷举的"唯一/最低"](anti-patterns/partial-year-annualization-and-unverified-superlatives.md) | 1-7 月 ×12/7 把增速从同期 +21% 夸成 +35.6%（北半球 1-7 月占全年 72–89%，南半球仅 44%）；只比了全章就写"唯一增长子目"（实为 6 个）；南半球淡季被读成"少而贵"（同期实为量价齐升）。三条标题结论交付后反转。改法：不年化只做同期比、全称断言先穷举并断言加总、跨国单价用同期相对指数 |
| [自写 md→docx 转换器四类静默渲染错](anti-patterns/md-to-docx-converter-silent-rendering-bugs.md) | 表头空白、多列表连号、引用块 `**` 原样显示、列表续行拆段且编号全"1."——文件照常打开、字数对得上，只有转 PDF 翻页才看得出；两份报告踩了四个。每次生成后 `soffice` 转 PDF、`pdftotext` 定位页、抽看四类构造 |
| [检查只核结构、不核渲染器接受的类型](anti-patterns/schema-check-narrower-than-renderer.md) | 检查器按写作规范只核"列数等于表头"，渲染器却只接受字符串单元格；富文本单元格过了检查、在 docx 阶段两轮报错，三份成品版本错开。改法：把渲染器的类型假设上提到检查器，用反例确认能拦住，再加覆盖全部块类型的渲染冒烟测试 |
| [批量替换断言中途失败，下一条检查对旧文件报"通过"](anti-patterns/batch-patch-assert-abort-masked-by-next-command.md) | "逐条 assert → 最后写回"的脚本，一条模式多带一个括号就整批不写；换行而非 `&&` 串起来的检查对未改文件打出"通过"；多文件时出现已改、未改、未执行三态。改法：先全部预检 `count==1` 一次列全，再统一写回，命令用 `&&`，写后 grep 复核
| [无头截图当手机验收结论](anti-patterns/render-verification-false-alarms.md) | 无头 Chrome 最小窗宽约 500px，390 宽截图伪装成横向溢出；锚点 URL 截图空白；面板视口模拟晚于首帧让"图表贴右"读到 scrollLeft=0。布局问题用 `scrollWidth`/`innerWidth` 量值判，把量值写进 `document.title` 让 `--dump-dom` 带出来 |
| [手工例外表的默认分支恰是出错分支](anti-patterns/manual-exception-table-default-branch-is-the-bug.md) | 缺陷只能人工确认，就用硬编码例外表兜——没登记的落进默认分支，而默认分支正是错的。5 首缺陷曲只填了 1 条，其余挂「待确认」TODO 静默带病上线 2 个月才被用户发现；三种静态信号全失效，靠录入序号（批次年代）+ 已知正确样本反验证提取法破局。教训：例外表默认必须 fail loud，「待确认」= 已知带病上线 |
| [macOS 自带 zip 打中文名包 Windows 乱码](anti-patterns/macos-zip-cli-never-sets-utf8-name-flag.md) | Apple 版 Info-ZIP 3.0 无论 locale、带不带 `-X` 都不写 UTF-8 文件名标志位（5 组对照全 N）；Mac 上解压正常所以本地验不出，Windows 按 GBK 解全乱。改 Python `zipfile` 打包，用 `flag_bits & 0x800` 自检，别用 `unzip -l` 验 |
| [用独立 IP 数判密钥分发](anti-patterns/distinct-ip-count-as-credential-sharing-signal.md) | "去过多少地方"≠"是否同时多处在用"：CI runner、探针、移动办公全被标成疑似泄露，两台机器各 2 把全误报；按档位豁免 + 点名豁免 + 并发窗口列（同 10 分钟 ≥2 IP），告警走私信不写日志 |
| [网页双流音频靠 JS 追赶同步](anti-patterns/dual-stream-web-audio-js-sync-on-mobile.md) | 两个 `<audio>` 各自缓冲，硬 seek/变速追赶在手机上必断续，两轮补丁测试全绿真机仍卡；根治是服务端预混单文件、播放器单流三源切换 |
| [把 it.fails 改成 it 就算翻正](anti-patterns/flipping-xfail-by-keyword-only.md) | 预期失败期间断言之后的世界从没执行过：按小时截断的幂等键会撞 24h 窗口、共享计数器被并发跑污染、邻居注释方向反了——翻正前过六条清单 |
| [无唯一约束的列上用 scalar_one_or_none](anti-patterns/scalar-one-or-none-on-non-unique-columns.md) | 断言"最多一行"只有数据库唯一约束能担保；合库/并发留下 45 对重复行后，AI 跑 50 分钟的结果在入库一步整批回滚、9 个任务连挂。三层修：查询不断言 + 去重建唯一索引 + 写路径 savepoint 兜底 |
| [web 进程里每次调用起一个浏览器](anti-patterns/per-call-browser-launch-in-web-process.md) | 每家公司 launch 一个 chromium，异常路径漏关 + driver 停掉 chromium 不死，25 家留下 305 个 chrome 进程，整站 66 分钟不可用；DB 全程健康、日志照常滚，容器里没 ps 靠 /proc 扫 + py-spy 定性 |

| 文档 | 踩坑场景 |
|------|---------|
| [碎片化多 Worker](anti-patterns/fragmented-workers.md) | 拆太碎导致每个 Worker 都不够聪明 |
| [便宜模型做判断](anti-patterns/cheap-model-judgment.md) | 省钱模型在筛选/判断任务上翻车 |
| [带本地 daemon 的 Skill 不配套关闭](anti-patterns/skill-with-local-daemon.md) | 装了带后台进程的 skill 不写 stop 脚本=本地后门 |
| [飞书机器人推文件权限踩坑](anti-patterns/feishu-bot-file-upload-scope-gotchas.md) | im:resource:upload 要加在"应用身份"且必须发版本审核才生效 |
| [表头模糊匹配子串方向陷阱](anti-patterns/fuzzy-header-match-substring-direction.md) | 别名⊆表头会误吞长表头；正解两遍匹配+精确占列排除 |
| [微信图文数据藏在图片里](anti-patterns/wechat-mp-data-in-images-not-text.md) | 计划表/分数线常是图片，文字可能与图片矛盾，以图片为准 |
| [同构文档合并整体读=模板化幻觉](anti-patterns/merged-homogeneous-docs-template-hallucination.md) | N 篇相似文档拼一起读，后半会被脑补成统一模板，应逐文件 grep |
| [批量整理票据默认全是正常票](anti-patterns/invoice-batch-assumes-all-normal.md) | 退票费/红冲/折扣/跨年票混在批次里，统一正则会崩或把退票费当票价汇进总额 |
| [DNS fallback 走代理致健康检查死锁](anti-patterns/mihomo-dns-fallback-deadlock-healthcheck.md) | Clash/mihomo fake-ip 下国外 DoH fallback 走代理→url-test 死锁→节点全标 Error→"用不起" |
| [REALITY 伪装目标升级 TLS 打挂全员握手](anti-patterns/reality-fronting-domain-tls-upgrade-breaks-handshake.md) | www.microsoft.com 升 PQ TLS 后不能再当 REALITY 偷证书目标→全员直连挂→像 IP 被封但换目标(apple)即恢复；localhost 自测定位 |
| [吞 stderr 把缺工具伪装成空数据](anti-patterns/silencing-stderr-hides-missing-tool-as-empty-data.md) | 诊断命令加 2>/dev/null 把 command-not-found 吞掉，空输出被当真实零值，根因判断走偏 |
| [GUI 客户端接远程 http MCP 两坑](anti-patterns/mcp-remote-http-client-gotchas.md) | Claude Desktop/WorkBuddy 用 mcp-remote：npx 必须绝对路径(app PATH 精简致 ENOENT)+ 加 --allow-http(拒非 HTTPS)；把命令拎到终端跑定位 |
| [源码装 MCP 后照抄注册命令](anti-patterns/mcp-source-install-copied-registration-command.md) | `claude mcp list` 绿灯≠GUI 能起（裸 node 在精简 PATH 下 ENOENT，`env -i` 实测）；默认 local 作用域只在当前目录生效要 `-s user`；`npm install` 先跑 prepare/install 脚本，审源码+lock 要在 install 前；npm 改 lock 挡 `git pull` |
| [自动化浏览器假象当应用 bug](anti-patterns/browser-automation-env-false-negatives.md) | 后台 rAF 停转/CDP 无原生双击/缓存旧页/headless WebGL 空白——先 console 探针证明事件到达，再谈改代码。**后台标签页还会节流流式输出、吞掉表单提交**：同一道题后台约 1.3 字/秒（43 条估 8 小时）、前台 20 秒答完（实跑 35 分钟收工），**吞吐估算差 30 倍**，据后台速率做的工期决策（把一家砍成 10 条子集）整个作废；另一家更极端，后台里按钮可点、点击被接受、25 秒无反应，标签页一激活排队的提交立刻 flush。节流因站点而异（同轮三家表现各不同，一家做 A/B 完全不受影响），**别用一家的实测速率估另一家** |
| [实时回调同步干重活，重试状态跨 Attempt 复用](anti-patterns/realtime-callback-blocking-and-global-attempt-state.md) | 回调只复制 primitive 快照并有界投递；readiness、写入确认和取消必须按 attempt 隔离 |
| [未抽样验证就照单全收 lint 报告](anti-patterns/trust-linter-output-without-sampling.md) | wiki lint 报 147 条"悬空链接"实为 0 条真悬空（工具不认 \|别名 语法）；批量修复前先抽 3-5 条验证，自引用也报错=最强信号 |
| [SEO 基建只验本地产物不验线上](anti-patterns/seo-verified-in-build-never-in-production.md) | 预渲染在 build/ 里验证通过却从未部署，静默失效 4 个月无人察觉（线上对爬虫仅 649 字节）；内容页排名 1.3–2.0、5990 展示只换 16 点击。验收只认 curl 线上 URL |
| [SPA 模板里硬编码页面级标签](anti-patterns/spa-template-hardcoded-page-level-tags.md) | index.html 是全路由共用模板，写死 canonical=每个子页宣称"首页才是权威版本"、放弃独立收录；不影响任何可见功能故潜伏极久。判据：每页恰好 1 条且指向自己 |
| [忽略预渲染序列化会重排属性](anti-patterns/prerender-serialization-reorders-attributes.md) | puppeteer 输出的是序列化 DOM，meta 属性按字母序重排；站长平台校验是固定顺序正则→验证失败且不给原因。逐字符比对，别只看"标签在不在" |
| [DNS 写入成功≠解析生效](anti-patterns/cloudflare-silent-dns-record-rejection.md) | Cloudflare 静默丢弃重复标签名（send.send.x.com）：API 返 success、UI 显示、GET 读得回，区文件不写→NXDOMAIN。探针二分 30 秒定位根因 |
| [视觉产物只读代码验收不真渲染](anti-patterns/visual-artifact-verified-by-reading-not-rendering.md) | CC 生成的设计稿注释里 `--font-*/--space-*` 的 `*/` 提前闭合注释，吞掉整个 `:root`、119 个 token 全失效；CSS 加载成功、排版还在，编码/括号/变量比对全绿——连去注释的正则都犯同一个错。判据必须写"附渲染截图" |
| [tmp_path 测不到重跑污染](anti-patterns/tmp-path-hides-rerun-pollution.md) | 每个用例发一个空目录=模拟一个永远不会有第二次的世界。225 测试全绿，真实重跑第二次切出新旧混杂 7 个文件、序号还撞车。产出路径由输入决定的功能，要专门造"地面是脏的"用例 |
| [未定义的 CSS 变量让整条声明作废](anti-patterns/undefined-css-var-kills-declaration.md) | 删了 `--accent-fg`，另一个页面还在引用→进度条填充变透明，进度在跑但看不见。不报错不回退，整条声明被丢弃；活过两轮审查，因为审查视野边界是 diff，被删对象的消费者不在 diff 里 |
| [指标绿的原因不是你以为的](anti-patterns/green-metric-measures-wrong-mechanism.md) | 用 `scrollWidth > clientWidth` 查布局破版返回 false——因为文字被挤成竖排、纵向坍缩把横向溢出吸收了。选指标要问"故障发生时它会变成什么"，答案是"正常范围"就换指标 |
| [正则给结构化数据脱敏遮错对象](anti-patterns/regex-redaction-on-structured-data.md) | 在 `{"key":"PASSWORD","value":"<真密码>"}` 上正则命中的是**标签**不是值——输出满屏 `<已遮蔽>` 而密码是明文，且同一份输出里既有遮对的也有遮漏的，肉眼分不出。脱敏没有反馈信号，所以"能不取的就不取"优于"取了再遮" |
| [定时任务只配失败告警](anti-patterns/scheduled-job-only-alerts-on-failure.md) | 三类失败：跑了失败／**根本没跑**／跑了成功但产物是空的。失败告警只覆盖第一类，而后两类是静默的。看门狗必须独立于被监控任务，判断依据要看**产物**不是运行记录；且每类告警都得人为触发过一次 |
| [报错建议的修法把守卫关掉了](anti-patterns/error-message-suggests-the-fix-that-silences-it.md) | `pg_dump` 因 RLS 拒绝导出（退出码 1，好的失败），报错说"会被 RLS 影响"→顺手加 `--enable-row-security`→**退出码 0、dump 里 0 行数据**，结构完整数据全无，下游"恢复演练"还因为数表不数行而放行。看到报错里的选项名先问：它让我读得全，还是让我不再被告知读不全 |
| [「X 点前触发义务」的规则会在 X 点前制造真空](anti-patterns/deadline-triggered-obligation-vacuum.md) | 「19:00 前被要求修改 → 当天改完」惩罚的是**早提 PR**——理性选择变成憋到明早再提，分支多活一夜、审查队列堆到早上，**规则达成了它想防止的事**。挪时点无效（改 18:00 只把规避提前到 17:00），解法是拆开**响应**（30 秒的事，可硬性要求）与**完成**（取决于改动大小，改为自己承诺+承诺有约束力）。AI 优化「逻辑自洽」，人优化「明天同事会怎么做」——规则的判据是激励相容，不是自洽 |
| [串行资源上的并发申领](anti-patterns/concurrent-claims-on-serial-resource.md) | 两个 PR 各自从迁移 `0003` 开始编号，双方本地全绿、两个 CI 也全绿——CI 只跑「本分支 vs main」，从不跑「两个待合分支互相」。冲突在**两份 diff 的交集**里，不属于任何一个 PR，**单 PR 视角结构性不可见**。drizzle 的 snapshot 是链式的，后合方无法手工解、必须整个重生成。同类：ADR 编号、changelog、`_journal.json`、错误码。只要 open PR > 1 且碰同一目录就横向比一次 |
| [照文档配事件钩子做埋点](anti-patterns/hook-instrumentation-double-fires-silently.md) | 三处会错全都不报错：文档说 matcher 是 `Task` 实为 `Agent`（永不触发，3 个对象零记录）；人手敲命令时两个事件**各触发一次**（人机比例直接翻倍，**数字看着完全正常**）；有的客户端把 `/命令` 就地展开、不产生工具调用（只在人这一侧漏，结论恰好符合直觉因而没人质疑）。漏记还有个「零」让人起疑，翻倍什么都不留——配置前先装 dump 探针看真实事件 JSON，入参结构从 `~/.claude/projects/*.jsonl` 历史调用里捞频次（50 带 / 8 不带，只看样例会以为是必填） |
| [改另一个副本的 hook 脚本，当前会话永远加载不到](anti-patterns/hook-edits-in-parallel-clone-never-load.md) | hook 路径锁在会话启动时的 `CLAUDE_PROJECT_DIR`，`cd` 到另一个 clone/worktree 不改变它。失败现象与「我代码写错了」**四项全同**（退出码/stdout/stderr/落盘结果），而你刚改完代码、第一嫌疑人必然是自己——离线用例全绿本该排除它，但直觉会解读成「用例没覆盖真实情况」，**于是回去改一份正确的实现**。排查顺序反过来：先在脚本顶部插一行 marker 确认加载的是哪个文件，再怀疑代码。多副本并行下高频 |
| [报「卡在别人那儿」之前不回查](anti-patterns/blocked-on-what-already-happened.md) | 一份「五件事卡在你这儿」的清单，逐条核实**只有一件成立**：两件已批准、一件路径根本不需要批准、一件前一天已裁。**沉默有三义**——已处理／不需处理／真没人处理——在报告者一侧完全同形，而处置相反（去合／自己动手／才是去催）。真正的阻塞常在自己手上（本例是他自己两条 PR 的 CI 红着），因为它不以「有人欠我」的形式出现所以不进清单。反面同源：给这条坑写条目时用工单号命名分支、正文没写 `Part of`，合并即把一张一件没做的卡标成 Done（时间戳差 2 秒）——**状态信号靠命名巧合传播，必然有时对有时错且错时无声**。第四层同源形态：agent 给后台采集进程挂了「退出时通知我」的等待器，进程退了但通知没送到，于是空等三小时——一条 `wc -l` 加文件 mtime 就看出四家数据早已齐（各 43/43，末次写入 13:46，发现时 17:00）。**根因不是通知不可靠，是把完成判定挂在了通知上**；判据要可自证：「达到目标条数且 N 分钟无增长」，任何时刻自己就能回答「好了吗」 |
| [把「结果断言」读成「实现机制」](anti-patterns/assertion-read-as-mechanism.md) | 规格里两类句子：**给形状的**（默认值、ID 前缀、字段何时铸造）和**给结果的**（「重复调用不产生新行」）。后者常在多种机制下都成立——本例那条在两种模型下都真，其中一种还更强，**它本来就没规定机制**，所谓「三本同档分册打架、裁决顺序帮不上」是定性错了。同一次里第二处同根：「要动别人刚合入 main 的代码，风险大」也是从措辞推的，一条 `git grep` 证伪——那个函数**零调用方**。三问判别法：形状还是结果／断言在对方机制下成不成立／每句「要动 X」核过没有。裁决还要点名**哪些旧注释的理由在新模型下方向反了**（本例 savepoint 那段：原本必须删的那行，现在删了就是把用户的草稿删掉） |
| [测试全绿，但拆掉修复它还是全绿](anti-patterns/guard-passes-without-the-fix.md) | 守卫写完要**真去拆掉修复跑一遍**，没转红就说明它守的不是你以为的东西——这一步是「测试存在」与「测试有效」之间唯一的分界线，而两者在 CI 绿勾里同形。一轮分页修复里踩到 **4 种**形态：fixture 触发不了缺陷（挑了单分片索引，缺陷只在多分片出现）／守卫绕过产品代码直连底层（验的是底层语义，把接线拆掉照样绿）／被断言的分支上游已 early-return 根本不可达／`xfail(strict=True)` 修好后没转红（测试没带上新参数，走的仍是降级路径）。省事的常驻做法：留一条**对照组**断言旧实现在该 fixture 上确实失败，把一次性动作变成持续守卫。数据：5 分片 4769 条 match_all 翻到底，仅 `_doc` 稳定少 1；换稀疏查询跨 3 个单分片索引则两种排序都不丢——「我试了一下没问题」完全不作数 |
| [持久化状态跨越部署边界](anti-patterns/persisted-state-crosses-deploy-boundary.md) | 客户端持有、跨请求回传的状态（分页游标／续传 token／序列化载荷／缓存键）一旦改格式，就等于让**新旧两版代码通过它通信**，而单测进程里只有一份代码，**结构上不可能覆盖**。本例：排序字段 1→2，而 ES 要求 `search_after` 长度恰等于 sort 字段数，线上在途的 1 值游标在部署瞬间全部 400；400 又被降级层包成「数据源查询失败」——那是下游熔断信号+计费豁免判据，且 `next_cursor` 变空 = 静默截断，正是这次改动本要消灭的东西。单测/集成/黑盒全绿。测法是手工拼上一版格式喂给新代码；修法按序：发请求前对账不兼容就自洽降级（别让下游硬错成为可达路径）→ 让形态恒定 → 让状态自描述。灰度下这不是过渡期问题，是持续到旧副本下线 |
| [孤儿 headless 浏览器空转烧 CPU](anti-patterns/orphaned-headless-browser-burns-cpu.md) | 自动化工具（agent-browser／puppeteer／playwright／浏览器类 skill）拉起的 headless Chrome 一旦成孤儿（**PPID=1**），就**没有窗口、不在 Dock、不在任何界面**——用户「已经关掉 Chrome」对它完全无效。实测 13 个子进程合计 **823% CPU**、挂 **31 小时**、系统 `idle` 归零。三个隐身参数：`--headless=new`（无窗口）／`--enable-unsafe-swiftshader`（GPU 走 CPU 软件模拟）／`--proxy-server=127.0.0.1:<已死端口>`（`lsof` 零监听）。profile 在临时目录，杀掉不丢任何用户数据。**SIGTERM 杀不动且会短暂恶化**（renderer 31%→70%），直接 `-9`。附带：Docker Desktop 的 VM 空转与容器负载**无关**——停掉 5 个容器后 CPU 102.0% / MEM 4268M **两个数一模一样**，只能重启 daemon；重启后 restart policy 非 `always` 的容器**不会自动回来**，而 daemon 已死时你查不到这个策略 |
| [清理后立刻采样，把饥饿反弹误读成新元凶](anti-patterns/post-cleanup-cpu-rebound-misread.md) | 杀掉占 823% 的进程后**立刻**采样，冒出 `mds` 97.7%、`fileproviderd` 96.2%、`duetexpertd` 50%、`suggestd` 48%——几分钟后全部沉底。当场给的解释「`ps` 的 %CPU 是生命周期累计均值所以虚高」**是错的**，`man ps` 一行证伪：macOS 是 **decaying average over up to a minute**（生命周期累计那是 Linux）。`ps` 没说谎，**那一分钟它们真在烧**——四个可延后的后台服务（索引／同步／建模）被饿了 31 小时，CPU 一释放就同时扑上来追赶积压；「同时冲高、又同时回落」这个形状本身就是证据。两条判据：①**清理后第一勺不是稳态**，等 3–5 分钟或用 CPU 时间增量法 ②「工具读数不准」是需要证据的断言、不是解释——两个时刻不一致最常见的原因是**这两个时刻之间真的变了**。同一份榜单上有的行是假象有的行是真的（Docker VM 那行经增量法验证是真的），**必须逐行验** |
| [MCP 的 filePath 不是寻址依据](anti-patterns/mcp-filepath-param-is-not-addressing.md) | 后端是有状态 GUI 应用（画布/编辑器）时，路径不存在既不报错也不新建，操作**静默落到当前活动文档**上——5 个 frame 全画进了别人的设计稿。而且非活动文档的修改**只在内存不落盘**，`cp` 出的副本**内部节点 id 与原件相同**、身份不独立，对副本的删除会串台到原件（实测把内存文档删空）。全程 `OK`＋读回符合预期＋截图正常，因为所有验证都建立在同一份内存状态上、**自证自洽无法证伪**。唯一有效的证据是 `ls -la` 的 mtime 与字节数；用内容 grep 验证会失败，因为两个副本内容一样、**没有区分力** |
| [生成配置只过 check 不真跑](anti-patterns/generated-config-validated-by-check-not-run.md) | sing-box 1.14 删了旧 DNS 格式，员工手机拒载；修复版 `check` 全绿上线，`run` 才 FATAL（`detour to an empty direct outbound`）。给自动升级的客户端下发生成配置，验证=最新版+仍在野最低版两个真实二进制真跑+真请求（假 UUID 会把服务端掐连接伪装成 `EOF`）；WARN 出现即处理；新旧字段无交集时按请求 UA 里的客户端版本分发、解析不出走"降级仍可用"的老写法，并记 UA 看版本分布 |
| [丢掉动作返回值，把「没执行」读成组件行为](anti-patterns/discarded-probe-output-reads-noop-as-behavior.md) | 把探针调用的输出 `> /dev/null`，只看下游状态变没变——**「调用压根没生效」与「被测对象就是这个行为」在你眼里完全同形**。实例：三次点击级联菜单一级分类，右列纹丝不动，于是给组件编了个「大概是 hover 展开」的模型并去手工派发鼠标事件；真相是 `--data-urlencode "@/dev/stdin"` 把 JS 当表单字段编码，三次**一次都没执行**，每次都返回 `{"error":"Uncaught"}`——而那个返回值被丢了。三次共享同一个坏拼法=同一个错误重复三遍，不是三个独立证据，但「连续三次都这样」的直觉会把错误结论**加固**。软失败（HTTP 200 里塞 error 字段）让 `set -e` 一个都不响。对策：返回值至少 `head -c 120` 留在视野里；换了载荷拼法先发一发 `1+1` 验通路；观察到「没变化」时先问「这一枪出膛了吗」再问「打在哪」 |
| [合成事件驱动不了框架组件](anti-patterns/synthetic-events-dont-drive-framework-components.md) | `el.click()` 点得动简单按钮，**却点不动悬停展开/级联/拖拽**，且失败静默（不抛错、DOM 不变）。实测同一个下拉：顶层展开 `.click()` ✅（**正是这一下制造了「click 可用」的错觉**），切换左列一级分类 `.click()` ❌、手工派发 `pointerover`+`mouseover`+`mouseenter` 仍 ❌，换 CDP 真实鼠标（`Input.dispatchMouseEvent`）一次成功。事件保真度是阶梯：**JS 合成 < 自动化注入 < 真机手势**，各级都有天花板（CDP 注入也不产生原生 `dblclick`）。对策：按交互类型选层级而非按顺手程度——需要指针轨迹的直接从第二级起步；一次失败就升级，别在层级 1 里堆花样；级联菜单每点一次结构就变，点完立刻回读再决定下一步选择器 |
| [计划里的参考代码在评审修复后不同步](anti-patterns/plan-reference-code-drifts-after-review-fix.md) | 「plan 写完整参考代码 → 实现者转写 → review 修实现」的流程里，**review 的输入是 diff，而 plan 在上一个提交里、不在 diff 中**，修复只落进 `src/`。漂移方向是单向的：只有被判定为错的那部分才会在代码侧被改掉，于是文档侧留下的**恰好是缺陷版**，还以「Step 3: 写最小实现」的指令形式躺着等人抄。实测案例：`promote()` 的参考实现可复活已过期会话、可对已认证 sid 静默换人、跨认证边界不换 sid（session fixation），终审在实现 diff 上抓到并修好了代码，**计划文件里那份原封不动**；re-review 判 Minor（确实不影响运行中代码），但漏看三点：它是指令不是描述、同一份计划还有六个任务没做且实现者必须读它、回滚重做会照抄。防法：把「计划/spec 里的对应代码块与签名」写进 fix wave 的显式条目——已完成任务的计划正文同样会被读；签名漂移可 grep 机器比对。判严重度时：文档不一致默认 Minor，但满足「会被照抄 + 涉安全 + 有未做完的下游任务」三条要升级 |
| [「纯 mock 单测」里藏着真实网络](anti-patterns/unmocked-network-in-pure-mock-tests.md) | 契约只写在文档里没落成机制，构造期的健康检查/版本对账就溜进了单测。平时只表现为「有点慢」——**谁都不会为「测试跑 4 分钟」立案**——直到沙箱把出网重定向到黑洞网段才变成挂死：`urlopen(timeout=5)` 的 timeout 是 socket 超时，**`getaddrinfo` 不受它约束**，同一个 bug 两种症状、其中一种被容忍了很久。而且探测发生在断言**之前**：一个专测 fail-fast 的用例根本走不到断言点，却仍然是绿的。三个可迁移点：①守卫要用 `pytest.fail`（`BaseException`）才穿得透遍地的 `except Exception:`，普通异常做的守卫会被降级层静默吞掉、比没有更糟 ②mock 的返回值选「与现状同构」的而非「看起来更干净」的（返回空集会让下游算出一条 drift warning 透进所有响应、改掉黄金预期；抛异常才是零行为变更）③放行按 marker 不按路径，忘打 marker 会炸出来而不是静默变慢。数据：227.66s→**7.80s**（29x），CPU **4%→75%**，1606 passed 逐项一致。**CPU 空闲率就是「测试在等谁」的读数** |
| [配置缺失被裸 except 吞成「上游故障」](anti-patterns/config-gap-masquerades-as-upstream-failure.md) | 一句降级文案同时是**机器判据**（计费豁免/下游熔断/告警分类）时，真正的风险不是有人改了它，而是**发出它的那条 `except` 覆盖面比文案描述的条件宽**——`.env` 缺一个 URL，f-string 拼出字面量 `"None/v1/oauth/access_token"`，`urllib` 构造时抛 `ValueError`，被 `except Exception` 吞成「数据源查询失败」。三个连锁后果彼此自洽因而不可见：**免掉了客户的费**（我方漏配却走故障豁免）、**对下游谎报数据源挂了**、**SLA 对着纯配置问题开故障单**；响应里唯一破绽是 `query_time_ms: 0.0`。两个隐形机制：①缺失的配置不 TypeError，而是生成「语法合法但语义荒谬」的值，失败推迟到下游且**形态与运行时故障同形**——事后按异常类型分辨是徒劳的，必须前置判定 ②**mock seam 之上有一条测试盲带**：单测只 mock HTTP 基元 `_request`，而 bug 恰在它的**入参构造**上，20+ 条单测一条也跑不到那几行。解法：专用 `ConfigError` 在发请求前抛（**地址和凭证一起判**，「有 key 就算配好了」是错觉）→ 排在裸 except **之前** → 走异常而非降级响应，使扣费根本不执行（账本零行，同授权预检）。注意「不走故障豁免」≠「该收钱」，两件事分开决定：返回 200+业务 warning 会照常计费，等于让客户为我方漏配付钱。排查窍门：找不走 fail-fast 的可选配置——本项目 5 个数据源里 4 个走 `_env()` 启动即失败，洞**只**在剩下那个裸 `os.environ.get` 上，两分钟排完 |
| [算共享受管文件的代价只算自己这一刀](anti-patterns/shared-gate-file-cost-weighed-without-sibling-tasks.md) | 改判据册会让评测成绩清零 ⇒ 决定「攒批再改」；而同批兄弟卡卡面 66 分钟前就要求同刀改、且它本来就要清零同一卷 ⇒ 边际成本为零。「谁在动它」的扫描只看得见已改到那几份文件的人：兄弟卡已开工、已改真源，照样显示 0 |
| [处置评审发现时写的订正，自己没被审](anti-patterns/review-fix-text-not-reviewed.md) | 两个 PR 各三轮冷审：4 条挡合并里 2 条出在「处置提交」，处置命中率 2/2；3 条落在「重建当时状态」的散文句上。改完重跑冷审直到零新增改，第 3 轮才收敛 |
| [守卫「没判」与「判过了」同形](anti-patterns/guard-skipped-is-not-guard-passed.md) | 文本匹配型守卫有三种结局：放行／拦下／**根本没认出这是受管动作**，而第三种与第一种逐字同形。把 `verified=<字面 sha> gh pr merge N` 写成 `verified=$(git rev-parse HEAD) …`，`$(` 让它不再是守卫认的赋值段、`gh` 前只剩一个空格（空格刻意不在分隔符集合里）⇒ 五条判据一格都没判，合并直接过去。六种写法实跑：尾注形态／字面赋值段／带 cd 行都认得出；两种命令替换形态认不出；**只差一个 `&&`** 就回到命令位并被正确拦下。同族前三次都是 deny（代价为零且当场学会），这次是 skip——**fail-closed 每失败一次都在教你，fail-open 每失败一次都在骗你**。装了第三只眼也只走 additionalContext 不是 deny，提示与工具结果一起回来时已经合完 |
| [为消一次闪烁清共享 state](anti-patterns/cleared-shared-state-to-fix-a-flicker.md) | `setRows(null)` 长得像局部动作，而 `rows → visible → current → ThreadPane` 这条链让它卸掉右栏——`ReplyComposer` 的输入框是组件内 state，**用户打了一半没发出的回复当场丢**，还多拉一次 messages，换来的也不是不闪（中栏改成闪「选一条会话」）。评审那条建议是对的（闪烁真实存在），错的是**处方作用面比问题大**。tsc/eslint/e2e 全绿——没人写「开着详情栏切页签」的用例，因为它要求同时持有选中项与未提交输入。判据：清空的代价按**最贵的那个消费者**算，单独问一句「有没有用户输入会被丢」；真要修就给数据打筛选标签 `{tab, rows}` 而不是清掉；范围外的顺手修代价超过收益就撤回 |
| [第三方验证组件的 success 回调里直接提交表单](anti-patterns/third-party-widget-success-callback-without-user-action.md) | 阿里云验证码 2.0 在 SDK 初始化失败（配置错或服务不可用）时，**页面一加载就自己调用 success**。回调里 `form.submit()` 之后，服务端原地重渲染同一个页面，页面又重新加载 SDK、又被自动调用一次，变成**无限自提交循环**。正确配置下不会出现，所以只在线上故障时才暴露。做法：在按钮的 capture 阶段只认 `isTrusted` 的点击，设一个一次性的 armed 标记，`fail` 回调里也清掉；验证时故意写错配置，放进真实浏览器，hook 住 `submit` 看有没有调用 |
| [假 DOM 漏掉同名的兄弟控件](anti-patterns/fake-dom-missing-sibling-controls-hides-name-collision.md) | 「有就复用、没有就新建」的 `setHidden("action","send")` 里，`form.elements["action"]` 拿到的是**同名的提交按钮**，只改了按钮的 value，并没有新建隐藏字段；`form.submit()` 又**不带任何按钮的值**，结果请求里根本没有 action，线上一条短信都发不出去。node 行为测试的假 `form.elements` 只放了 `phone`，只断言提交次数，所以测试是绿的，2978 个单测全过，最后是整分支终审在真实浏览器里用 `FormData` 才看到。做法：假 DOM 按真实模板把控件放全，断言要检查实际提交的数据，查找隐藏字段时限定 `input[type=hidden]` |
| [用「默认空授权」关掉一批付费功能](anti-patterns/empty-default-gate-collateral-denial.md) | 需求是「免费号不开付费项」，实现写成「授权集为空」：同一道闸后面的零成本方法论剧本也被一起关了，可服务说明、路由技能、安装脚本都让 AI 第一步就调它。生产 56/56 试用号中招，858 次调用里剧本成功 0 次；预检拒绝不落账本、不打日志，撞了多少次统计不出来；回归测试还把剧本和付费项放在一起断言「不能有」。做法：默认集显式写出来，意图的两半各一条断言；给闸门加新项时逐个账户类型过一遍；对说明里点名的必调工具做可达性检查；拒绝要计数；回填只追加、限定命名空间、声明部署当天一次性 |
| [用调试采集器的账号去跑审计](anti-patterns/audit-account-doubles-as-debug-account.md) | 带记忆的 AI 会"记得"你调试时反复问过的品牌，并在正式审计里主动提起它——**污染方向固定**，只抬高自家命中、不抬高竞品，正好把「这一轮有没有进步」答反。决定性证据是回答里泄出「你之前关注的锂电池、保温杯」——这两个品类不在本轮任何一道 prompt 里，是调试时拿来试手的。43 题×4 家：表观提及 11→16，剔除 5 条带指代的记录后**精确回到 11**，推荐类命中率 15%→5%、竞品排名第 9→第 11 也全数归位；不扣就会得出"命中率翻三倍、分发起效"，而实际生态分发连续两轮是 0。可识别但不可逆（无法知道没记忆时本来会怎么答），只能整条剔除取保守口径。审计账号与调试账号必须分开，调试优先用与被测品牌无关的词 |
| [整份样式表失效却因页面内容太少而藏久](anti-patterns/dead-stylesheet-hidden-by-thin-page.md) | `/faq` 的 style.less **半年来整份从未生效**，两个独立死因叠加：值写成 `36rem / 192` 手工除法（craco-less 走 Less 4 默认 `parens-division`，括号外 `/` 不求值 → 输出 `font-size:36rem/192` 非法值，整条声明被丢弃）＋ 外层包 `:global`（项目不开 CSS Modules，成了非法伪类）。只有不含除法、不在 `:global` 里的属性活着（`background`/`text-align`/`color`），肉眼像「CSS 没加载」，`getComputedStyle` 一眼可辨（`max-width` 计算值 `none`、h1 14px 而非 36px）。**藏住它的不是没人看，是那时页面上只有一行「暂无常见问题」**，而那行恰好只用到没坏的属性 —— 缺陷可见性取决于内容量，不取决于检查频率；同文件第三条死规则（antd 5 的 `.ant-collapse-content-box`）同样零症状共存。拦截靠产物 grep 而非源码审查：`grep -o "[0-9.]*rem/[0-9]*" build/static/css/*.css` 须为 0，且横向对比兄弟页面定位到 12 处全在同一 chunk |
| [桌面/移动双轨样式靠特异性分胜负](anti-patterns/dual-track-responsive-specificity-mismatch.md) | **媒体查询不提升特异性**：桌面块 4 个类、移动端块 3 个类，而移动端元素同时带两轨的根类（`.faq` + `.faq-nopx`），两条都命中 → 4 层赢，写在后面的媒体查询也没用。只要桌面那侧长期是死的，错位就零症状；**把死规则修活的那一刻它就变成隐性 breaking change** —— 实测移动端问题标题被压到 **3.12px**。双轨 rem 还会把它放大成数量级错误：桌面 1rem≈视口/10（1600 下 160px）、移动端 1rem=37.5px，同一个 `0.0833rem` 在两轨是 13.33px vs 3.12px（反推与实测吻合）。改法是两侧层级拉平、承载元素也对齐（字号写在 `.ant-collapse-body` 而非其 `p` 上），胜负交给源码顺序。验收要双视口量 `getComputedStyle` —— 只看桌面的话，那一版是全绿的 |
| [懒渲染组件吃掉预渲染正文](anti-patterns/lazy-rendered-panels-missing-from-prerender.md) | antd Collapse/Tabs 默认懒渲染，未展开面板的 children **从未挂载**，预渲染取首帧 DOM，于是产物里 14 个问题、**0 条答案**；而字节数、字数、页面数、FAQPage `mainEntity` 全部是绿的 —— **「标记里有、页面上没有」正是 Google 对 FAQPage 手动处罚的靶子**。改法逐条 `forceRender`。第二层是权衡不是铁律：正文仍在 `display:none` 里，搜索引擎看得到，但部分 AI 抓取管道取 `document.body.innerText` 而它按定义丢弃 `display:none` 子树 → 本例默认全展开，代价（页面变长、不便速览）与一行回退要写明。验收用「三数一致 + 逐条命中」，别用字数（580→2,106 字那个涨幅，不加 forceRender 也照样有） |
| [构建脚本的容错分支不产出派生文件](anti-patterns/fallback-branch-skips-derived-artifacts.md) | prebuild 抓新闻失败时「沿用旧快照」，那条 `return` 同时跳过了 sitemap 与**预渲染 include 清单**的重算：于是一份与该接口毫无关系的本地内容（站内文章）被连坐 —— 少一条 sitemap 是慢点被发现，少一条预渲染清单是**这页根本没有静态 HTML**，差一个数量级。**降级的边界应该是「哪些输入拿不到」，不是「哪一步跳过」**：失败路径用「旧远端索引 + 当前本地内容」照常重算全部派生产物。另一半：本地源坏了要 fail loud（退出码 1），远端抖动才 fail soft，两类不共用一个 catch。容错分支要真跑 —— `NEWS_SNAPSHOT_ORIGIN=http://127.0.0.1:9`（discard 端口立即拒连）零成本注入，两条失败路径都跑 |
| [预渲染 + 懒加载路由 = hydration 必败](anti-patterns/prerender-lazy-routes-break-hydration.md) | 全站 `React.lazy` + 全局 `<Suspense fallback>`：客户端首帧 chunk 未到、渲染的是 Loading，与完整静态 HTML 不符 → #418 → #423 整树改走客户端渲染。**对爬虫零影响**（静态 HTML 完整），但 hydration 的性能收益全数吃掉；不报业务错、没有测试会红，于是每个改动者都要重新怀疑一次自己。根因有两个候选（lazy/Suspense vs AntD 6 cssinjs 注入顺序），**未用非压缩 React 坐实，已如实标注**。可复用的是**对照产物法**：`git worktree add` 改动前的 commit 另建一份产物，在「这次完全没碰」的页面上比报错种类与条数 —— 同样的错 = 既有缺陷；只有你改的页面报 = 你引入的。把「要不要回滚」从猜变成判 |
| [用源码的写法去校验预渲染产物](anti-patterns/prerender-output-verification-false-negatives.md) | 产物是**序列化出来的 DOM**，照源码写法去匹配会连撞四个假阴性：① 正则数到的 `ant-collapse-item` 其实在注入的 `<style>` 里（统计 DOM 前一律先剥 `<script>/<style>`）；② 按书写顺序写的属性正则全落空 —— puppeteer 按字母序重排属性、Helmet 还多带 `data-rh`，一度误判「description 0 条、canonical 缺失」（用单属性锚点或直接解析 DOM）；③ 去标签时把标签换成空格，`<strong>` 分段的句子被切断 —— **两个问题两套归一化**：问字数→换空格，问「这句在不在」→ 去掉全部空白再比；④ **`serve -s` 的 `-s` 把所有子路径重写到 `/index.html`，重写发生在文件查找之前**，实测（serve 14.2.6）`/faq` 与 `/faq/` 都返回首页外壳，验的根本不是目标页 —— 用不带 `-s` 的 serve 或 `python3 -m http.server`（后者 301 到 `/faq/`，curl 要带 `-L`） |
| [共用表格只管骨架，单元格散在各页](anti-patterns/shared-grid-skeleton-only-cells-per-page.md) | DataGrid 只负责行、键盘、列宽，单元格长相（标题 + 副标、分布条、时间）和表底提示条由各页自己写、自己挂 ⇒ 「对齐原型」退化成逐页改，横切包改了组件、调用方没换，负责人看到的还是旧表。正确顺序：**先补全基础组件**（全站一致的东西内建、按能力自动生成；一套标准单元格；声明式列定义），**再逐页只换组件**，并用机器检查拦住页面里手写的单元格样式；验收以页面截图为准，不以「组件已存在」为准 |
| [上下文压缩丢了「往哪派活」的约定](anti-patterns/compaction-drops-dispatch-convention.md) | 协调会话原本把写代码的活派到两台执行机，压缩后摘要只留「在做什么」不留「往哪派」，整天退回开本机会话，执行机闲置、IP 变了、运行时丢了都没人发现。派活约定当场落持久记忆；连接写 `.local` 机器名不写 IP；派前体检；用户问「怎么不用 X 了」先搜自己的对话记录 |
| [角色夹具坏了，三种角色的用例照样全绿](anti-patterns/role-fixture-silently-collapses-to-no-role.md) | 夹具 id 少一位，服务端解析身份抛错后兜底成「无角色」，三种角色渲染成同一个页面；每个角色只断言共有内容，所以整组一直全绿，直到一条断言第一次依赖角色才红。按角色分支的用例至少要一条「不同角色看到的不一样」的断言；用例开头先断言角色本身；id 用产品的生成函数造 |
| [业务校验里用 `NODE_ENV === "test"` 放行夹具，在 E2E 生产构建下被常量折叠](anti-patterns/node-env-test-branch-folded-in-e2e-build.md) | 域名校验用 `process.env.NODE_ENV === "test"` 放行 `.example`，Vitest 全绿，`next build && next start` 的 Playwright E2E 把它常量折叠为 `false`，一举打挂 5 个 E2E shard；二次修又漏了全仓 135 处 `.test` 种子并误把真实 ICANN gTLD `.inc`/`.ltd` 拉黑。禁止业务校验按 `NODE_ENV` 分叉，先扫全仓 E2E 夹具后缀再用生产构建实跑 |
| [共享包用 `readFileSync(new URL("./data.dat", import.meta.url))` 在 Next.js 服务端打包必炸 500](anti-patterns/new-url-import-meta-rewritten-by-nextjs-server-bundle.md) | 共享包直传 `new URL("./public_suffix_list.dat", import.meta.url)` 给 `readFileSync`，Node/Vitest/Worker 正常，Next.js 服务端打包改写成假 URL 导致接口 100% 返 500；直接删掉又触发 Worker AST 资产门空集哨兵退出码 2。保留静态 `new URL` 供资产门识别，先校验 `protocol === "file:"` 再 `fileURLToPath`，失败回退到祖先目录 `packages/shared/` 并在缓存前校验规则条数门槛 |
| [盲信 IMAP SEARCH HEADER 精确匹配并取 `uids[0]`，别名张冠李戴且误判已发送](anti-patterns/imap-custom-header-search-broad-match-takes-first-uid.md) | 企业邮局对自定义头 `SEARCH HEADER x-touch2-ref` 不做精确匹配，实测返回 `[11, 12]`；盲取升序第一个 `uids[0]` 把旧信改写后的 `Message-ID` 写给新信，导致对方回信永久归不上线程、`needs_verify` 误判已发送。`SEARCH` 只当粗筛，必须按 UID 降序分批拉头做客户端精确比对；缺头/截断/互异重复头不入缓存并保底 `unknown`，同时单封 `incomplete` 不得阻断整个邮箱的 INBOX 扫描 |
| [正则字面量里的裸反引号卡死简易词法门禁扫描器](anti-patterns/regex-backtick-trips-lightweight-lexer-gate.md) | RFC 5322 `atext` 正则字面量中直接写裸反引号，本地单测/ESLint/tsc/构建全绿，但仓库轻量单遍词法扫描器（`tools/file-length`）不识别 JS 正则上下文，将其误判为未闭合模板字符串并卡死在 `tpl` 状态打挂 CI。正则字符类里反引号统一写成等价的 `\x60`，写完顺手跑仓库 `tools/*` 静态门禁 |

### Experiments — 对比实验

| 文档 | 实验内容 |
|------|---------|
| [高约束多语种社交短文案：同模型降温到 0.2 反杀贵 9 倍的强模型](experiments/2026-11-30-social-copy-temp-02-vs-sonnet5.md) | 49 条 9 语种同批样本三臂双盲评测：prompt 调四版卡在 3.51，把 `gpt-5.4-mini` 温度从 `0.7` 降到 `0.2` 零涨价飙到 **3.98 / 5.00**（4–5 分 75.5%、p95 反降 7%），全面反杀贵 9.2×、慢 6.7× 的 `claude-sonnet-5 @ 0.3`（3.69，3 条 1 分全是无依据脑补）。规则密集+严禁越界的短文案先测降温再换贵模型 |
| [长会话里协调位（Claude）和执行位（Codex）谁更耗 token](experiments/2026-11-28-long-claude-session-vs-codex-token-cost.md) | Codex 每批开发 + 冷审 50～80 万（四批 ≥214 万，开发日志被覆盖是下限）；同一 Claude 协调会话上下文 77 万、每步重读，一批验收累计千万级，高两个数量级。派活省的是写码那部分，协调位贵在会话长：到断点就写交接换新会话 |
| [Skill vs Pipeline 全量对比](experiments/2026-03-12-skill-vs-pipeline.md) | 4 种架构方案的完整数据 |
| [遗留系统图谱证据门禁](experiments/2026-09-01-legacy-atlas-evidence-gates.md) | 4,314 个源码输入 + 实库 + Windows 状态机的结构/运行双门禁实验 |
| [两发法：第三方集成验证](experiments/2026-09-03-two-shot-probe-third-party-integration.md) | 只打一发会把「被前置闸挡住」误读成「格式不对」——三发受控对照，每次只改一个变量 |
| [写技能前先跑无技能基线](experiments/2026-09-10-skill-tdd-baseline-vs-with-skill.md) | 「记录一条需求」的技能：基线子会话不核前提、转而去读实现（63 次调用）；有技能后 5 条断言逐条找一手来源、不读实现——token 与用时**没降**，预算从「读实现」搬到「核前提」，该看的指标是转述有没有被核过 |
| [CI 按读依赖图选测（剧本）](experiments/2026-10-22-ci-read-map-playbook-selection.md) | 9800 个测试的读取追踪 × 4 块区域清空重跑：剧本 630 个读取方、清空后 587 个失败全在其中、隐藏依赖 0；`data/`、`platforms/`、渲染规范分别撞上全局导入期读取、模块导入期读取、会话夹具只记首个使用者，未启用。另否定「报告分片被打包测试拖慢」：三段时间里跑测试占 88% |
| [双模型独立成稿做国别调研](experiments/2026-11-25-dual-model-independent-drafts-for-country-briefing.md) | 六国出访资料分两组：单稿 + 他模型校验抓到 12 条、补漏 0；两模型独立写再对照抓到 14 条、补漏 3，其中三国签证全错。校验者只纠错不补漏；时效性强的章节值得双稿 |

### Templates — 可复用模板

| 文档 | 用途 |
|------|------|
| [adding-requirement 技能](templates/skill-adding-requirement.md) | 冻结期「记录一条需求」：核前提 → 查复发 → 落卡，附移植时要换的字段表；SKILL.md 原文可直接落 `~/.claude/skills/` |

## 内容来源

- **一手实验**：自己的 Claude Code 项目实战（带数据）
- **官方文档**：[Anthropic Best Practices](https://code.claude.com/docs/en/best-practices)、[How Anthropic Teams Use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- **社区精华**：从高星 repo 和文章中提炼共识

## 使用方式

1. **新项目启动前**：读 foundations/ 建立基础
2. **遇到架构决策时**：查 patterns/ 找参考
3. **踩坑后**：查 anti-patterns/ 看别人是不是也踩过
4. **想验证某个假设时**：参考 experiments/ 的实验方法

## 贡献

欢迎提交你的实战经验！详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

MIT
