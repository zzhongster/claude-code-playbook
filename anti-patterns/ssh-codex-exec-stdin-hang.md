# `ssh` 远程调用 `codex exec` 未闭合 stdin 导致静默挂起

## 现象

本机协调会话通过 `ssh` 在远端执行机（MacBook Air / Mac mini）上非交互启动只读 Codex 复评会话：

```bash
ssh user@host 'codex exec --skip-git-repo-check -s read-only -o REPORT.md "$(cat PROMPT.md)"'
```

命令既不报错也不产出输出，日志停在 `Reading additional input from stdin...` 后无限期挂起直到超时。看起来像远端网络卡死、Codex 卡住或 API 无响应。

## 根因

- **`codex exec` 检测到 stdin 不是终端（TTY）时会尝试从 stdin 追加读取输入**：通过 `ssh` 执行远端命令时，远端进程的 stdin 绑定在 ssh 通道上（非 TTY）；
- **本地侧 `ssh` 没有加 `-n`，不会主动关闭标准输入**：只要本地调用方的 stdin 仍开着，远端 `codex exec` 就会一直等待 EOF，永远等不到输入结束，于是静默挂起；
- **把大段 prompt 塞进 `"$(cat PROMPT.md)"` 命令行展开还有第二层坑**：prompt 里一旦出现单引号、反引号、`$` 或超过参数长度限制，还会触发远端 shell 语法错误（如英文撇号 `sender's` 报 `unmatched '`）。

## 正确做法

1. **远端调用 `codex exec` 一律加 `ssh -n` 并用文件重定向传 prompt**：

```bash
ssh -n user@host '
  export PATH=$HOME/tt-exec/node22/bin:$HOME/tt-exec/npm-global/bin:$PATH
  cd /tmp/review-dir
  codex exec --skip-git-repo-check -s read-only -o REPORT.md - < PROMPT.md
'
```

   - `ssh -n` 将 ssh 自身的 stdin 重定向自 `/dev/null`，切断本地管道挂起；
   - `- < PROMPT.md` 让 `codex exec` 明确从远端文件读入 prompt 并在文件末尾立即收到 EOF，同时彻底规避 shell 引号转义问题；
2. **复杂 prompt 先写本地文件再 `scp` 到远端**：不要用嵌套 `ssh '...'` 里的远程 heredoc 拼带英文撇号或反引号的长文本。

## 判据

任何自动化脚本里经 `ssh` 调 `codex exec` 时，核对两处：**`ssh` 是否带了 `-n`**、**prompt 是否走 `- < PROMPT.md` 文件重定向而非位置参数展开**。缺任一处都属于隐蔽挂起雷。
