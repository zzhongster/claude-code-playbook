# 反模式：同步大文件导出在 Chromium 正常，但在 macOS/iOS 企微 WebKit 必撞 60 秒首字节超时报 `Load failed`

## 一句话结论

把耗时可能超过 60 秒的报告/文件导出做成「单次同步 HTTP `GET` 等待全部渲染完再发首字节」，在 Windows Chrome / Electron 下能撑过去，但在 **macOS / iOS 企业微信内置浏览器（WKWebView / `NSURLSession`）与 Safari** 下，首字节等待（TTFB）一超过 **60 秒**就会被系统硬掐断并向前端抛出 `TypeError: Load failed`——哪怕服务端几秒后其实正常生成了 200 OK。大文件导出必须改为「异步作业 + 轮询 + 成品直下」，并且后台渲染要与 `asyncio` 默认线程池隔离。

## 场景

- Web 应用提供重型导出（如 100+ 页含数百张图片的 PPTX/PDF/Excel 生成），且用户群包含 macOS/iOS 企业微信或 Safari。
- 前端用 `fetch(url)` 等待整个文件返回后再 `res.blob()` 触发下载。
- 后端 `GET /export` 在线程池里串行跑完几十秒甚至一两分钟的渲染与打包，全部结束后才返回 `Response(content=bytes)`。

## 踩坑经历

2026-12-08，`trade-ai` 生产任务 `#2775`（浙江迪亚服饰有限公司，109 家有效企业、104 家本地产品图）在 macOS 企微导出 PPT 时连续 4 次「每次走到最后都提示 `Load failed`」。

### 现场法医证据（Nginx 日志 + 数据库）

1. **同一时间线精准卡在 60 秒**：
   - 第 4 次尝试：`10:44:59` 开始轮询进度 → **`10:46:00`（刚好 61s）** 前端停止轮询并弹 `Load failed` → 8 秒后 `10:46:08` 服务端其实返回 `200 OK`（总耗时 69s）。
   - Nginx 访问日志记为 `200 73532`（约 72KB，刚好塞进一个内核 TCP 发送缓冲后收到客户端 RST）；对比正常 Windows 企微（Chromium/Electron 内核）同类导出均为 12–26MB 正常下完；同期一条 iPhone 企微 WebKit 导出 `#2761` 也记录了 `499 0`。
2. **两层叠加根因**：
   - **协议层**：macOS/iOS WebKit 底层 `NSURLSession` 对 `fetch()` 默认 `timeoutIntervalForRequest = 60s`。同步接口 TTFB = 整份渲染耗时（69–86s），必撞 60s 墙；而且失败后用户反复重试，同一任务并发跑 2–3 份渲染把 CPU 打满，耗时从 69s 进一步恶化到 86s。
   - **渲染层**：数据库核对 `#2775` **外链图片为 0**（全部本地化），69 秒全花在主循环里**单线程串行**对 ~436 张图片执行 2x 超采样 `render_studio_card_image` + 圆角遮罩 + `JPEG optimize=True`，且在进入渲染前 `cover_shots()` / `product_shots()` 重复调用两次并同步生成 PPT 根本不用的 HTML 预览图 `_card_v2`。

## 改异步后最容易踩的 5 个次生坑（本次冷审 + 独立测试 + CI 实抓）

把同步导出改异步时，只做「起后台任务 + 内存字典 + `FileResponse`」很容易踩出以下 5 个工程坑，这次通过「开发 / 独立测试 / 只读冷审」三会话与 2 核 CI 全部提前抓了出来：

1. **后台渲染直接用 `asyncio.to_thread` 饿死主服务（2 核 CI 实爆）**：
   - Python 3.13 默认线程池上限是 `min(32, cpu_count + 4)`，2 核容器只有 6 个线程。并发起 6 个长耗时 PPT 渲染就会把默认线程池全部占满，后续任何 `POST /jobs` 里的 `asyncio.to_thread`、FastAPI sync 依赖、甚至 `FileResponse` 读盘都会排队超时。
   - **做法**：为重型渲染建**专用有界 `ThreadPoolExecutor(max_workers=4)`**，用 `loop.run_in_executor(_RENDER_EXECUTOR, ...)` 与默认线程池彻底隔离。
2. **只按导出参数做运行中去重，会返回编辑前的旧报告**：
   - 用户启动导出 → 关弹窗 → 改了企业顺序或商品名 → 再点导出，若去重键不含报告内容快照，会误复用仍在跑的旧作业。
   - **做法**：对有序报告数据（封面 + 有序推荐/企业展示字段 + 调研列 + 本地图片 stat 摘要）算快照哈希纳入去重键。
3. **成品文件在 `FileResponse` 打开前被 TTL / 上限清理删掉**：
   - 下载接口查到文件存在后，若另一任务恰好完成触发清理，文件在 `FileResponse` 打开前就会被删，直接 500。
   - **做法**：锁内递增下载租约 `active_downloads += 1`，清理跳过 `active_downloads > 0`；在自定义 `FileResponse.__call__` 的 `finally` + `__del__` 幂等释放，且在 `acquire_download` 前先 `await db.commit()` 避免依赖 teardown 异常跳过响应导致租约泄漏。
4. **后台协程被取消或超时后卡死 `running` / 迟到线程覆盖终态**：
   - 用 `asyncio.wait_for(..., timeout=JOB_RUN_TIMEOUT_SECONDS)` 保证不依赖轮询或线程池空闲即可原生触发超时；在 `done_callback` 兜底处理启动前取消；工作线程写盘和 `os.replace` 发布前再次持锁校验 `status == "running"`，已失效则丢弃结果不落盘。
5. **磁盘图片缓存只用 `mtime_ns` 不用内容指纹，以及 WebKit 过早 `revokeObjectURL`**：
   - `cp -p` / 同秒覆写会保留 `mtime_ns` 导致缓存返回旧图；已读入内存的本地图片直接用 `hashlib.blake2b(raw, digest_size=16)` 做键，微秒级且 100% 准确。
   - 前端 `a.click()` 后不要同步立刻 `URL.revokeObjectURL(objUrl)`，延迟 10 秒释放避免 WebKit 异步接管下载时 Blob 失效；且 401/403/404 等确定性错误立即停止轮询，读响应体超时时保留原非 2xx 状态码不改写成 408。

## 排查清单（下次遇到 WebKit / 企微 `Load failed`）

1. 看 Nginx 访问日志里该请求的 **开始到结束耗时** 与 **发出字节数**：若恰好在 ~60s 断开且日志出现 `499 0` 或 `200 <几十KB>`，基本可锁定 WebKit `NSURLSession` 60 秒首字节超时。
2. 先核对耗时构成（外链下载 vs 本地 CPU 串行计算 vs 无用副作用预处理），不要凭感觉猜外链慢。
3. 导出类耗时无上界的接口，一律用「异步作业（专用线程池 + 租约 + 原生超时 + 孤儿清理）+ 轮询 + 成品直下（TTFB < 100ms）」，同时并行化 CPU 渲染并加内容指纹缓存。

## 来源

- `yichayun/trade-ai` Issue #558 / PR #559（2026-12-08，发布 `v0.11.22`）
