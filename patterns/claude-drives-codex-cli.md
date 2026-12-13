# Claude 派活给 Codex：用 `codex exec` 当执行位和冷审位

## 一句话结论

Claude 当协调位，用 `codex exec` 非交互地把「写代码」和「只读冷审」派给 Codex。Codex 只改工作区、不提交；它报的「做完了」「测试通过」一律不作数，由 Claude 读 diff、在沙箱外重跑测试、补提交。**退出码 0 只说明它跑到了头，不说明活做成了。**

## 场景

- 一张卡要写的代码量大，想让另一家模型写，Claude 负责拆活、验收、提交、建 PR；
- 提 PR 前要一道**和作者不共享上下文、也不共享模型盲区**的冷审；
- 规格/文档改口径后要多轮复核到零红。

## 配方

以下命令 2026-11-24 在 codex-cli 0.166 上实测过。二进制用 ChatGPT App 自带的那份（`/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`，下文记作 `$CODEX`）。模型和推理档位读 `~/.codex/config.toml`，要临时换就加 `-m <模型>` 或 `-c model_reasoning_effort="high"`。

| 场景 | 命令 | 要点 |
|---|---|---|
| ① 只读冷审 / 调研 | `$CODEX exec -s read-only -C <wt> --json -o out.md - < prompt.md` | 每轮开**新会话**，别续接写代码的那个会话，否则上下文就不冷了 |
| ② 写代码 | `$CODEX exec -s workspace-write -C <wt> --json -o out.md - < prompt.md` | 在 Claude 建好的独立 worktree 里跑；**它提交不了**（见坑 1），提交由 Claude 做 |
| ③ 续写 / 回修 | `$CODEX exec -c sandbox_mode="workspace-write" --json -o out.md resume <thread_id> - < prompt.md` | ⚠️ **沙箱档位不沿用原会话**（0.171 实测，1129）：原会话是 `workspace-write`，续接时不写 `-c sandbox_mode=…` 就落回只读，Codex 写文件报 `PermissionError`（如 `.codex-write-probe`），却照样 `exit=0 status=completed`、交回一份「改不了」的报告——两轮回修就这么白跑。要联网再加 `-c sandbox_workspace_write.network_access=true`。`resume` 不收 `-s`/`-C`，档位只能用 `-c` 给；**必须在原目录跑**（默认按 cwd 过滤会话）；exec 级参数如 `--skip-git-repo-check` 要写在 `resume` **前面** |
| ④ 定向复核 | 同 ①，新会话 | prompt 只给「上一轮红项清单 + 修订 diff」，问两件事：每条闭合了没有，有没有引出新矛盾（**不再开放扩新题**；顺带看到的红线级问题照报）。prompt 头写明「第 N 轮 / 上限 3 轮」 |

> **冷审轮次封顶与止损规矩（2026-12-14 张中定）**：单刀冷审默认最多 **3 轮**（大改最多 4 轮）——第 1 轮全量冷审，第 2 轮起一律走 ④ 定向复核；只有红线违背、主路径/真实场景错误、测试失败或新回归标 `[RED]` 打回，正则/自然语言/启发式解析的无限长尾变体记 `[NOTE]` 不打回（`[NOTE]` 落卡面或测试用例清单）；连续 2 轮红项同类＝方案问题，停修补回协调位重议方案；满 3 轮仍未零红或连续 2 轮仅剩长尾拉锯时**立刻停循环报张中拍板**，严禁滚成十轮以上拉锯战（见 [unbounded-cold-review-regex-whack-a-mole](../anti-patterns/unbounded-cold-review-regex-whack-a-mole.md)）。

`thread_id` 从 `--json` 事件流的第一行 `{"type":"thread.started","thread_id":"…"}` 里取。续接后 `thread_id` 不变。

### 包装脚本（三条路径实跑过）

```bash
#!/usr/bin/env bash
# codex-run.sh ro|rw <工作目录> <prompt 文件> <产物目录>
# codex-run.sh resume <工作目录> <prompt 文件> <产物目录> <thread_id>
# 产物：out.md · events.jsonl · err.log · thread_id · DONE（退出码 + turn 状态）
set -u
mode=$1 dir=$2 prompt=$3 out=$4 tid=${5:-}
CODEX=${CODEX_BIN:-/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex}
mkdir -p "$out"; rm -f "$out/DONE" "$out/out.md"
cd "$dir" || { echo "exit=2 status=bad_dir" > "$out/DONE"; exit 2; }
common=(--json -o "$out/out.md")
git -C "$dir" rev-parse --git-dir >/dev/null 2>&1 || common=(--skip-git-repo-check "${common[@]}")
case $mode in
  ro)     "$CODEX" exec -s read-only       -C "$dir" "${common[@]}" - ;;
  rw)     "$CODEX" exec -s workspace-write -C "$dir" "${common[@]}" - ;;
  resume) "$CODEX" exec -c sandbox_mode="workspace-write" "${common[@]}" resume "$tid" - ;;  # 不写这个 -c 会落回只读（0.171）
  *) echo "exit=2 status=bad_mode" > "$out/DONE"; exit 2 ;;
esac < "$prompt" > "$out/events.jsonl" 2> "$out/err.log"
rc=$?
sed -nE '1s/.*"thread_id":"([^"]+)".*/\1/p' "$out/events.jsonl" > "$out/thread_id"
[ -s "$out/thread_id" ] || [ -z "$tid" ] || echo "$tid" > "$out/thread_id"
st=$(grep -oE '"type":"turn\.(completed|failed)"' "$out/events.jsonl" | tail -1 | sed -E 's/.*turn\.//; s/"//')
echo "exit=$rc status=${st:-none}" > "$out/DONE"
exit $rc
```

实测结果（0.166，1124）：只读、可写、续接三条路径都是 `exit=0 status=completed`（⚠️ 续接那条当时只验了「跑得完」，没验「写得进」；1129 在 0.171 上发现不加 `-c sandbox_mode` 写不进，见表 ③）；模型不可用是 `exit=1`、`turn.failed`、**不生成 out.md**；二进制路径错是 `exit=127 status=none`；目录不存在是 `exit=2 status=bad_dir`。

### 后台跑，等结束标记

一轮写代码常要 5–30 分钟，Claude 不要前台干等：

1. 用 Bash 的 `run_in_background` 跑 `codex-run.sh`；
2. 用 Monitor 或 until 循环等 `DONE` 出现：`until [ -f out/DONE ]; do sleep 30; done; cat out/DONE`；
3. **别套 `timeout`**：macOS 自带没有这个命令，`timeout 1500 codex …` 直接退 127，那一轮冷审根本没跑（1115 实例）。

### 执行机上的派活队列：开发、冷审、测试三会话（1129 起）

分工原则见 [claude-plans-codex-executes-three-sessions](claude-plans-codex-executes-three-sessions.md)。下面是落在执行机上的那份队列脚本，`~/tt-exec/queue/tt-queue.sh` v3。1129 起 air、mini 两台用同一份脚本（两台 md5 一致），各机的 `config`（codex 路径、负载上限）保持各自的实况。切换当晚两台各在线上队列跑了一张演练卡：三个会话的 thread_id 互不相同，三棵工作树也互不相同。协调位 ssh 上去亲手跑了测试，air 是 1 个文件 21 条全过，mini 是 1 个文件 18 条全过。mini 那次等 `running/` 空等了 33 分钟。

**一张卡怎么走**

```
tt-enqueue.sh <卡号>
  → 开发   <卡号>   codex exec -s workspace-write -C ~/tt-exec/wt<卡号>      （新会话）
  → 队列在沙箱外把开发树打成快照提交 refs/tt/<卡号>/dev-r<轮>
  → 冷审   r<卡号>  codex exec -s read-only       -C ~/tt-exec/rv-<卡号>    （新会话，并行）
  → 测试   t<卡号>  codex exec -s workspace-write -C ~/tt-exec/ts-<卡号>    （新会话，并行，只许写测试文件）
  → 测试树打成提交 refs/tt/<卡号>/test-r<轮>；diff 里有测试文件以外的路径 = 守卫判红，转人工
  → 两边都过：测试提交并进开发树、重出补丁，done/<卡号>
  → 任一边有红：测试提交并进开发树，红项写进 TASK，退回开发再修；本次入队起修满 MAXFIX 轮仍红，failed/<卡号>
```

**几个做法，各自为什么**

- **快照用临时 index 加 `commit-tree`，挂在独立的 ref 上，不动开发树的 HEAD 和 index。** Codex 在 linked worktree 里提交不了（坑 1），所以由守护进程在沙箱外打快照。直接提交到开发分支会让开发会话下一轮的 `git add -A && git diff --cached` 不再是「全部轮次合计」。
  ```bash
  idx=$(mktemp); rm -f "$idx"
  GIT_INDEX_FILE=$idx git -C "$W" read-tree "$H" && GIT_INDEX_FILE=$idx git -C "$W" add -A . \
    && tree=$(GIT_INDEX_FILE=$idx git -C "$W" write-tree) && git -C "$W" commit-tree "$tree" -p "$H" -m 快照
  ```
  执行机上没配 git 身份（mini 的 `user.name` 是空的），就用 `GIT_AUTHOR_*` / `GIT_COMMITTER_*` 环境变量给，不改机器的全局配置。
- **快照要能重打。** 同一轮重新入队（转人工后、done 后只冷审复审）时轮次不变，可开发树内容已经变了。只看「这一轮有没有快照」就会让冷审和测试审到旧内容。所以每次起冷审或测试前，都拿开发树当前的 tree 和已有快照的 tree 比，不同就重打。测试提交放回开发树前也要核两件事：它是基于当前快照打的；开发树里还没放过。不核的话，重复 apply 会失败，被误判成转人工（1129 第二轮假演练专门测过这几种）。
- **冷审树和测试树从快照检出，再 `git reset <开发起点>`。** HEAD 退回开发的起点，工作区留快照内容，于是 `git diff HEAD` 加上未跟踪文件，正好就是开发的改动，冷审提示词几乎不用改。下一轮先 `reset --hard && clean -fd`，再检出新快照。`node_modules` 是忽略文件，`clean` 不会删掉，复装很快。
- **测试会话只许写测试文件，这一条做不成硬限制**，所以用两道：提示词里写明，事后由队列查 diff。模式放在 `config` 的 `TESTPAT` 里，默认是 `.test/.spec` 文件，加上 `__tests__/`、`__fixtures__/`、`fixtures/`、`__snapshots__/`、`e2e/` 几个目录。动了模式以外的任何一个文件，整轮判红、转人工，越界的提交留在 `refs/tt/<卡号>/test-r<轮>` 供人看。
- **回修每轮起一个新的开发会话**（沿用老队列的做法），红项靠追加进 `TASK.md` 传过去，测试会话写的失败用例已经由队列放进开发树。所以队列里不需要配方 ③ 的 `resume`；手工派活、想续接同一个开发会话时才用它。
- **逻辑卡的测试会话用自己的库** `tt_<卡号>_t`，不和开发共用 `tt_<卡号>`。
- **每个阶段的 `queue.log` 都写工作树路径、快照 sha 和 Codex 的 thread_id**（加 `--json` 从第一行取），三会话三棵树是不是真的互不相同，看日志就能核。
- **验收仍归协调位**：队列的「通过」只说明两个 Codex 会话都说过，测试命令由 Claude ssh 上去亲手跑、看原始输出。

**怎么入队、怎么等**

- 入队一律用 `bash ~/tt-exec/queue/tt-enqueue.sh <卡号>`，不要直接 `touch pending/<卡号>`（原因见坑 12、13）。只冷审一张做完的卡用 `tt-enqueue.sh r<卡号>`。
- 等结果只认 `done/<卡号>`、`failed/<卡号>` 这两个标记，读完标记再去读 `pack<卡号>/RESULT`：
  ```bash
  until ssh -o BatchMode=yes -o ConnectTimeout=10 <机器> \
    'ls ~/tt-exec/queue/done ~/tt-exec/queue/failed | grep -qx <卡号>'; do sleep 60; done
  ```
  别把 `RESULT` 文件「存在」当完成（坑 14）；ssh 必须带 `BatchMode` 和 `ConnectTimeout`，否则一次卡住的连接会让等待循环永远不返回。
- **`prompt.txt` 每轮都复用，转人工后重新入队时要改成通用写法**，比如「读 TASK.md 全文，修末尾各退回节和验收方裁定里的全部 🔴」。不要写成「只修上一轮那几条」。队列每轮会把新红项追加进 TASK，但开发会话照 prompt 办：1129 有张卡的 prompt 写了「只修那两条」，其余红项连续三轮都标着「没修」，最后修满轮数转了人工。

**改队列脚本本身**

- 守护进程是裸起的长跑 bash，原地改它正在读的文件会读到半新半旧的内容，而且它每轮都重读 `config`、每次起冷审都重读提示词。新提示词换新文件名，新脚本放旁边，切换时 `cp` 出备份再 `mv` 替换，然后重启守护进程。
- 先在一份独立的队列目录里起第二个实例试（`TT_Q=<目录> bash tt-queue.sh`），`config` 里把 `CODEX` 换成假脚本，几分钟就能把通过、红项回流、修满转人工、守卫判红、接手半程卡这五条分支各跑一遍，再换真 codex 跑一张小演练卡。
- 老守护进程收完一张卡，同一轮就会派出下一张，所以只要 `pending` 不空，从外面几乎看不到 `running/` 为空的时候。机器一直忙的话，切换可能要等很久；实在要切，先问派活的各线能不能放 `STOP` 排空。
- 切换要等 `running/` 空：等它空的那一刻再放 `STOP`，不打断任何在跑的卡，`pending` 也只憋住半分钟。1129 的切换脚本是 `~/tt-exec/queue/staging/tt-swap-1129.sh`。
- 重启守护进程要 `nohup … </dev/null >/dev/null 2>&1 &`，不然它会跟着 ssh 会话一起退出，所有线的等待循环都会静默挂住。起完断开 ssh，再用 `tt-queue-status.sh` 确认 `alive=1`。

### 非代码用途：联网调研、成稿、交叉校验（1125 实测）

一份国别调研报告里，Codex 做了四件事：评审方案、写三国事实表、找某省企业线索、校验 Claude 写的另外三国。用法：

```bash
cd <scratchpad 里的工作目录>   # 放好 schema.md（格式与纪律）和 plan.md
codex exec --skip-git-repo-check -m gpt-5.6-sol -s read-only \
  -c 'tools.web_search=true' -o result.md "先读当前目录的 schema.md……" < /dev/null > run.log 2>&1
```

- **不在 git 仓库里**就要 `--skip-git-repo-check`；只读沙箱写不了文件，成品靠 `-o` 拿最后一条消息，所以 prompt 里写"只把完整结果作为最终消息输出"。
- **格式与纪律放成文件**（每条事实带来源链接、可信度、冲突并列、不编造金额），prompt 里让它先读；Claude 子代理读同一份，两边产出才能直接对照、合并。
- **耗时长**：调研类单任务 25–100 分钟。几路可以并行跑（同时开过 3 个 `codex exec`，互不影响）。
- **stderr 不能当进度条**：日志里大段 `failed to refresh available models`、MCP 鉴权报错，最长 30 分钟没有新行，但进程还活着、最后正常交稿。判断活没活用 `pgrep -f <输出文件名>`，判断完没完等后台任务通知。
- **联网开关**：`-c tools.web_search=true` 下它的产出带大量可点的原始链接；没有做不加这个开关的对照，是否必需未验证。
- 它给的事实和链接同样要核：作为校验者时它的结论被照单全收、链接没人打开过，事后得补核关键几条。双稿对照的效果见 [实验：双模型独立成稿](../experiments/2026-11-25-dual-model-independent-drafts-for-country-briefing.md)。

## 派活 prompt 怎么写

Codex 拿不到 Claude 的会话上下文，也读不到 Claude 的 hook。prompt 就是它能拿到的全部：

- **为什么做**：一两句，跟判据放在一起（判据随子任务走、理由留在母卡上，是跑偏的主要来源）；
- **范围**：只许动哪些目录；共享文件不许碰，要碰就停下来报；
- **硬规矩**：仓库的约定原文贴进去或点名文件让它先读（`AGENTS.md`、规格目录）；
- **不提交**：写明「只改文件，不要 git commit / push」，省得它花一轮去撞提交权限；
- **交回格式**：改了哪些文件、跑了哪些命令、每条命令的**原始输出**和通过/跳过数、没做完的、偏离了哪里。要它贴原始输出，不要它总结。

冷审 prompt 另加三样：diff 范围（`git diff origin/main...HEAD`）、红线清单、**旧口径词表**（要它对全树 grep，不只读 diff，见坑 6）。

## 收尾核验清单（Codex 每轮交回后，Claude 必做）

1. `git status` + `git diff` 读实物，核范围有没有越界；
2. **在沙箱外重跑测试**，看逐条 passed / skipped 计数，不看 Codex 的报告（见坑 2、3）；
3. 查有没有「为过门改形」（见坑 4）；
4. 提交由 Claude 做，提交信息里写明哪部分是 Codex 写的；
5. 冷审的红项对着卡面裁，不照单全收（见坑 5）。

## 坑

| # | 现象 | 怎么办 | 来源 |
|---|---|---|---|
| 1 | `workspace-write` 在 linked worktree 里 `git commit` 失败：`Unable to create …/.git/worktrees/<名>/index.lock: Operation not permitted`。`--add-dir <主 clone>/.git` 也放不开 | Codex 只改不提交，Claude 提交 | 1124 实测 |
| 2 | 沙箱连不上本机 Docker / Postgres（EPERM），集成测试整片 skipped，它照样报「通过」 | 集成测试一律由 Claude 在本机重跑；第一次实跑红过 24 条，全是夹具问题 | 约 8 份会话归档，1115–1119 |
| 3 | 报的通过数是改动之前跑的（换了模块导出，三个单测里的 mock 没跟着改） | 只认 Claude 自己最后一次跑的数 | 1118 归档 |
| 4 | 为过长度门把整个导出文件压成一行 | diff 里看到格式大面积变化就追问为什么 | 1118 归档 |
| 5 | 冷审定级偏高；把卡面已裁定的取舍也判成 🔴 | 冷审只出发现，裁决在协调位 | 1027 对比、1115 归档 |
| 6 | 只读 diff 查不出「改了口径、别处旧句没跟着改」；开放式冷审两轮各十几条红、不收敛 | 给旧口径词表全树 grep；第三轮起改成定向复核（配方 ④）。一次九轮才零红，先自己 grep 清一遍再派能省掉大半轮次 | 1115、1118 归档 |
| 7 | 任务没做成（提交被拒、写文件被拒）时退出码仍是 0，`turn.completed` 照常出现 | 完成信号只当「跑完了」用，做没做成看实物 | 1124 实测 |
| 8 | `~/.local/bin/codex`（0.144，独立安装的旧版）用 ChatGPT 账号跑报错退 1，报错原文是 `The 'gpt-6.1-sol' model is not supported when using Codex with a ChatGPT account` | 根因是 `config.toml` 里的默认模型在旧版 + ChatGPT 账号下不可用，不是旧版整体不能用。1125 实测：`gpt-6.2-sol`、`gpt-6-sol` 同样报错，**`-m gpt-5.6-sol` 正常跑完**。先用 `codex exec -m <候选> "只回复 OK"` 逐个试，或直接用 ChatGPT App 自带的那份 | 1027 观察，1124 复核仍退 1，1125 查明原因 |
| 9 | 仓库的 `.codex/hooks.json` 未提交时，worktree 里的 PreToolUse hook 一道都不响；hook 脚本依赖 `CLAUDE_PROJECT_DIR` | 外部 agent 的产出只能靠 git pre-commit、CI 必需检查和 Claude 冷核兜底 | 1027 观察，**1124 未复核** |
| 10 | Codex 在跑时机器忙，带墙钟预算的测试会超时，main 基线同样红 | 判红前先跑 main 基线对照 | 1118 归档 |
| 11 | stderr 里有大量无关报错（某个 skill 缺 frontmatter、某个 MCP 要 OAuth），不影响结果 | 判成败看 `DONE` 和 events，不看 err.log 有没有 ERROR | 1124 实测 |
| 12 | 转人工后重新入队（直接 `touch pending/<卡号>`），旧的 `failed/<卡号>` 要等守护进程出队那一刻才删；名额满的时候这段要等好几分钟。这期间起的等待循环会立刻撞上旧标记返回，真结果出来时已经没人在等，看上去就是「后台等结果的任务断了、没收到通知」 | 用 `tt-enqueue.sh`，入队时先删旧标记和旧结果 | 1129 从队列日志的时间推出来的：1448、1426、1427、1376social 都是转人工后几分钟内又重新入队。这是最可能的原因，但还没有对上一次具体的通知丢失 |
| 13 | 重新入队不清 `ROUND`，轮数已经超过 `MAXFIX` 的卡只审一轮就再次转人工，日志里「第 3 轮…修满 2 轮仍红」一再出现，修复循环形同虚设 | `tt-enqueue.sh` 记下入队时的轮次 `ROUND0`，上限按「本次入队起修了几轮」算 | 同上 |
| 14 | 等待循环把 `RESULT` 存在当完成：开发一结束就写 `ok:…`，这时冷审还没开始；还有一类是拿 `ls a b` 的输出是否为空判断两个目录都空，可 `ls` 列多个目录时总会打印目录名标题，所以永远不空，循环永远不返回 | 只认 `done/`、`failed/`；判目录空用 `ls 目录 \| grep -c .` 逐个判 | 1129，前一条见子会话的等待命令，后一条是本次演练自己踩的 |

## 数据支撑

- **同题冷审对比，只有一张 PR（1027）**：Codex（gpt-6.1-sol，high，6.5 分钟）报 2 条正确性 bug，全真，定级偏高，漏了测试缺口；Cursor（composer-2.5，2.3 分钟）报 4 条，全真，偏测试和文档，漏掉那两条正确性 bug，结论是「批」。两家互补。样本量 1，不足以排名。
- **分工落地（1115–1123，一个 TS monorepo 的十几张卡）**：「Codex 写、Claude 收尾」，加「Codex 只读冷审 + Claude 冷读 + 按路径的专项 auditor」。反例库里有十余条是 Codex 冷审或自查发现的（死锁、幂等基线、回填空值语义、租户设置校验等）。
- **1119 起该项目停用 Cursor**：写代码交给 Codex 或 Claude 子 agent（各用独立 worktree），冷审用 Codex 只读新会话。Cursor 带 `--force --trust` 跑长任务曾连断两次（HTTP/2 keepalive），续写要先让它按 `git status` 盘点再补。

## 适用范围

- 适用于：Claude Code 当协调位，本机装了 ChatGPT App 带的 codex CLI、用 ChatGPT 账号登录；有 CI 必需检查兜底的仓库。
- 不适用于：需要连本机数据库、Docker、内网服务才能验证的活（沙箱连不上，只能交回 Claude 跑）；要 Codex 自己提交、推送、建 PR 的流程（worktree 里提交不了，也不该让它碰）。
- 验证面：上述实据都来自**同一个仓库**，加 1124 在临时仓库里的命令实测。CLI 参数随版本变化快，换版本后先跑一遍包装脚本的三条路径。

## 相关

- [claude-plans-codex-executes-three-sessions](claude-plans-codex-executes-three-sessions.md)：分工原则——Claude 定方案，Codex 分开发、冷审、测试三个会话执行
- [linux-vm-codex-exec-slot](linux-vm-codex-exec-slot.md)：在 Ubuntu 24.04 KVM 宿主机上增设独立 Codex 执行位 VM（AppArmor `bwrap` 放行、SSH 1455 登录与队列 Linux 适配）
- [fresh-context-cold-review-before-pr](fresh-context-cold-review-before-pr.md)：冷审为什么要干净上下文
- [whole-branch-review-catches-emergent-defects](whole-branch-review-catches-emergent-defects.md)
- [cross-project-task-handoff](cross-project-task-handoff.md)
