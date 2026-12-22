# 反模式：主进程多线程并发跑 WeasyPrint，且只靠 `RLIMIT_CORE=0` 防 Linux core dump 卡死

## 一句话结论

WeasyPrint 底层依赖的 Pango / Cairo / Fontconfig / GLib 是**非线程安全 C 扩展**，放进 Uvicorn 主进程用 `asyncio.to_thread` 无锁并发运行，轻则当场 `free(): invalid pointer`，重则污染 glibc 堆后由其他线程（如 `libcrypto.so.3`）踩雷触发 `SIGSEGV` 带崩整站。更隐蔽的是：Linux 宿主机 `core_pattern` 以管道 `|` 交给 ABRT 时会忽略 `RLIMIT_CORE=0`，单次崩溃白白把服务僵持 60–97 秒。根治必须**独立短命子进程 + `PR_SET_DUMPABLE=0` + 专用有界线程池 + 渲染前释放 DB 事务 + `TMPDIR` 回收 + 有界 stderr 文件**一套配齐。

---

## 现场与数据

2026-12-21 至 2026-12-22，`trade-ai` 生产机（CentOS 7 Docker 宿主机，WeasyPrint 69.0）连续两天在深度报告 PDF 预渲染期间触发 2 次段错误，导致全站 `POST /api/deep-report` 等接口报 `HTTP 502` 并打断所有在跑后台任务（Issue `#606` / PR `#607` / `v0.11.44`）：

| 时间（北京时间） | 触发背景 | 容器/内核报错 | 停机放大效应 |
|---|---|---|---|
| `2026-12-21 11:03:42` | `#1691`、`#1681`、`#1690` 等 3–4 份深度报告同秒级并发 `asyncio.to_thread(render_html_to_pdf_bytes)` | 容器日志：`free(): invalid pointer`；内核：`traps: uvicorn general protection in libc.so.6` → `SIGSEGV` | `abrt-hook-ccpp` 写 core dump 卡死 **66 秒**，写完因 `ProcessUnpackaged=no` 直接删除 |
| `2026-12-22 16:16:19` | `#1789` 预渲染 PDF 跑到 `Step 7 / fontTools.subset`，同时约 10 份报告并发联网请求 | 内核：`uvicorn segfault ... in libcrypto.so.3` → `SIGSEGV` | `abrt-hook-ccpp` 僵持 **97 秒** 后删 core，Nginx 随后 25 秒 502，总停机 **~2 分钟**，打断 **9 个**深度报告 |

---

## 四个叠加陷阱（含冷审拦出的 3 个次生坑）

### 1. 症状错位：C 扩展堆破坏不一定死在自己身上
第 1 次崩溃明确死在 WeasyPrint 并发时的 `free(): invalid pointer`（`libc.so.6`）；第 2 次崩溃表面落在 `libcrypto.so.3`，但紧贴着 WeasyPrint 渲染与 GC 释放未关闭的 `TCPTransport`。一旦共享进程内发生原生库堆破坏，崩溃现场经常漂移到完全无关的 SSL/GC 线程，极易误判成 TLS/网络库问题。

### 2. Linux 管道式 `core_pattern` 会忽略 `RLIMIT_CORE=0`
查看宿主机 `/proc/sys/kernel/core_pattern`：

```text
|/usr/libexec/abrt-hook-ccpp %s %c %p %u %g %t e %P %I %h
```

按 Linux `core(5)` 规范，当 `core_pattern` 以 `|` 开头通过管道投递给用户态处理器时，内核会忽略 `RLIMIT_CORE=0`（仍会拉起 `abrt-hook-ccpp`，由后者决定是否写盘）。因此：
- 仅在 `docker-compose.yml` 加 `ulimits: { core: 0 }` 是对主进程/容器层的必要兜底（`abrt-hook-ccpp` 会检查 `%c`）；
- **子进程入口必须同时执行 `prctl(PR_SET_DUMPABLE, 0)`**，从内核层彻底禁止对该进程收集 core dump，杜绝崩溃时僵持 60–97 秒。

### 3. 简单套「子进程 + 同步锁」会踩进 3 个次生坑（独立冷审第 1 轮全拦出）

| 次生坑 | 为什么会炸 | 正确解法 |
|---|---|---|
| **排队占满默认线程池 + 持 DB 事务撞 60s 超时** | `asyncio.to_thread` 先占默认工作线程再等 `BoundedSemaphore`；若直接把专用池 `max_workers` 设为 `1`，既有单测里 monkeypatch 渲染函数的并发竞态用例会死锁，且等待线程池本身的时间不计入 `queue_timeout`。同时下载接口在等待渲染时仍持有未关闭的 DB 事务（生产 Postgres 配了 `idle_in_transaction_session_timeout=60s`，3 份报告排队必超） | 独立有界线程池 `ThreadPoolExecutor(max_workers=max(8, concurrency * 4))` 隔离默认池；真正并发数仍由 `_RENDER_SLOTS.acquire(timeout=queue_timeout)` 锁在 `1`；下载入口提取 HTML/缓存后立即 `await db.rollback()`，渲染完再按原 HTML 条件短事务回写 |
| **子进程被杀后 WeasyPrint 字体目录永久泄漏** | WeasyPrint 69.0 的 `FontConfiguration` 处理 `@font-face` 时会在系统 `/tmp` 自行 `mkdtemp(prefix="weasyprint-")` 拷贝十几 MB 字体文件，靠 `__del__` 清理；`SIGSEGV`/`SIGABRT`/超时 `SIGKILL` 不会跑析构函数 | 启动子进程前将 `env["TMPDIR"] = env["TMP"] = env["TEMP"] = parent_temp_dir`，把 WeasyPrint 自建目录全锁进父进程的 `TemporaryDirectory`，任何退出路径都能 100% 回收 |
| **`capture_output=True, text=True` 内存无界 + 解码掩盖信号** | 子进程吐海量 stderr 会撑爆父进程内存；更糟的是 Python 在检查 `returncode` 之前先按 UTF-8 严格解码，原生库吐一个非法字节（`0xff`）就会先抛 `UnicodeDecodeError`，直接跳过 `SIGSEGV` / 缺依赖（exit 78）异常分类 | `stdout=subprocess.DEVNULL`；`stderr` 重定向到临时目录内的 `stderr.log` 文件；**先按 `returncode` 定异常类别**，再只读前 4096 字节、`decode("utf-8", errors="replace")`、脱敏查询串凭据、截断 500 字符记日志 |

### 4. 顺带教训：发版评估重启影响必须核对启动清理代码，别凭记忆外推「支持断点续跑」
发版前曾误判普通推荐任务（`tasks` 表）像开发报告（`MarketReportTask`）一样支持重启自动断点续跑；实际核对 `app/main.py` 后才确认只有 `MarketReportTask` 会自动续跑，`tasks` 表里处于 `running` 的任务会在启动清理被直接置为 `failed`（本次发版实测打断 2 个在跑普通任务）。评估发版中断窗口前，必须直接读启动清理 SQL。

---

## 推荐标准形态（`weasyprint_runner.py` 骨架）

1. **直接以脚本路径启动轻量解释器**：`[sys.executable, str(Path(__file__).resolve()), f"--input={in_path}", f"--output={out_path}", f"--base-url={base_url}"]`（`--参数=值` 防止以 `-` 开头的值被 argparse 误判），不走 `-m app.services...`，避免子进程执行 `app/__init__.py` 导入 FastAPI / SQLAlchemy / torch。
2. **HTML 预处理留在父进程，原生渲染进子进程**：纯 Python 的 HTML/CSS 预处理和缓存键计算保留在父进程（兼容所有单测 monkeypatch），仅 `weasyprint.HTML(...).write_pdf(...)` 放子进程，进程退出即彻底归还全部 C 堆与字体内存。
3. **双层超时 + 信号识别**：显式校验 `timeout` 与 `queue_timeout` 为有限正数；子进程退出码 `< 0` 解析 `signal.Signals(-rc).name`，缺依赖返回专用退出码 `78` 映射回 `ImportError` 子类保持调用方兼容。
4. **容器 + 子进程双重禁 core dump**：`docker-compose.yml` 为所有运行容器配 `ulimits: { core: 0 }`（注意生效需 `docker compose up -d --no-build --no-deps <svc>` 重建容器并重启 `nginx`，仅 `docker restart` 不生效），子进程内再调 `RLIMIT_CORE=(0, 0)` + Linux `prctl(PR_SET_DUMPABLE, 0)`。

---

## 验证数据（2026-12-22 实测）

- **自动化单测**：新增 `server/tests/test_weasyprint_runner.py` 52 项（真实短命子进程覆测 `SIGSEGV`/`SIGABRT`/超时/`TMPDIR` 字体目录回收/非法 UTF-8 字节/凭据脱敏/并发排队/事务释放/Compose 配置），叠加既有深度报告套件共 `110 passed, 10 skipped, 0 failed`；合并后 Ubuntu 全量后端测试中全部 PDF 与 WeasyPrint 用例 0 失败。
- **24 生产机上线实测（`v0.11.44 / e08e3ca`）**：
  - `docker inspect` 确认 `Ulimits=[core=0:0]`、容器内 `ulimit -c = 0`；
  - 容器内子进程探针实测 `rlimit=(0, 0), dumpable=0`；
  - 生产真实 PingFang/Inter/Noto 字体 2 路并发子进程渲染：`sizes=[1123285, 1123285], pages=[2, 2], leaked_tmp=0`，`RestartCount=0`。

---

## 相关

- [per-call-browser-launch-in-web-process](per-call-browser-launch-in-web-process.md)：同样是把重型原生渲染组件直接塞进 Web 主进程导致整站不可用的教训
- [fork-pool-inherits-parent-heap](fork-pool-inherits-parent-heap.md)：多进程隔离绝不要在带连接池/多线程的 Web 进程里走 `fork`
- [fresh-context-cold-review-before-pr](../patterns/fresh-context-cold-review-before-pr.md)：本案 3 个次生坑全部由独立只读冷审第 1 轮挖出，第 2 轮定向复核零红收口
