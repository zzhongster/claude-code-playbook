# 用整行共享 `updated_at` 当子域业务 CAS 条件

## 现象

邮箱连接试发后，后台异步执行外部 DKIM 探测（向诊断收件域 BCC 一封试发邮件，等待跨洋投递入库并验签，总耗时约 8–12 秒），拿到选择器后按快照做 CAS（Compare-And-Swap）写回 `domain_auth` 字段，避免覆盖用户期间发起的重新检测或改配。

单测、集成测试、CI、e2e 全绿，但部署到 staging 真机实测时，前端弹窗和列表页一直停在 `DKIM 未配置`。查 worker 结构化日志发现：**探测本身其实全绿，偏偏在写库一步静默返回 `updated: false` 把结果丢了**。

精确时间线（2026-12-16 北京时间，真实 staging 日志）：

| 时刻 | 事件 |
|---|---|
| `19:28:30.581` | 试发路由读取邮箱连接快照，记下整行 `updated_at` 并投递异步探测任务 |
| `19:28:43.662` | 后台每 2 分钟运行一次的收件箱轮询任务 `outreach.inbound` 扫到新邮件，调用 `advanceInboundCursor` 推进 `inbound_last_uid`，并按数据模型规范顺手写了 `SET updated_at = now()` |
| `19:28:46.693` | 外部探测在第 11.95 秒成功提取并验证了真实 DKIM 选择器 `atne2609`，执行 `persistDiscoveredDkimAuth` 的 `UPDATE ... WHERE updated_at = $snapshotUpdatedAt` —— 受影响行数 `0`，静默丢弃发现结果 |

## 根因

1. **把整行共享的簿记列当成子域业务版本号**：`updated_at` 属于整张表的变更审计列，任何无关业务列（如收件游标 `inbound_last_uid`、发送计数、心跳状态）每次写入都会刷新它。用它给长达数秒至数十秒的异步子域写回做 CAS，等于让所有后台高频任务都成为该写回的竞态对手。
2. **单测与集成测试结构性盲区**：单元测试和常规集成测试里没有并发运行的 cron 定时任务，也不会在「读快照」和「异步写回」之间插入无关列的更新，因此 100% 绿灯，上线真环境才稳定复现。
3. **跨时区比较时间戳快照的连带坑**（修复阶段顺带暴露）：
   - Postgres `timestamptz::text` 依赖当前数据库会话的 `TimeZone`（`Asia/Shanghai` 输出 `+08`，`UTC` 输出 `+00`），应用层用字符串相等比对会跨时区误判不等；
   - 改用 `to_char(col AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS.US"Z"')` 虽然消了时区，但格式串里的 `SS.US` 会被仓库的域名/隐私泄露静态检查误判为 `.us` 顶级域名而打红 CI。

## 正确做法

1. **CAS 只绑定该子域专属的代次/状态列，与无关高频列解耦**：
   - 写回条件只校验本子域真实关心的字段集合（本例为 `last_health_check_at` + `domain_auth` 关键态 + 绑定代次 + 凭据指纹），彻底移出整行共享的 `updated_at`；
   - 其他高频任务（如 `advanceInboundCursor`）照常推进游标和 `updated_at`，不碰 `last_health_check_at`，两个子域互不干扰。
2. **子域时间戳代次做严格单调微秒推进**：
   - 写回或重新检测更新 `last_health_check_at` 时，使用：
     ```sql
     GREATEST($checkedAt::timestamptz, COALESCE(last_health_check_at + interval '1 microsecond', $checkedAt::timestamptz))
     ```
   - 防止同毫秒并发或时钟回拨/历史时间戳覆盖复用旧代次。
3. **跨时区无损序列化时间戳快照**：
   - 读快照与 CAS 对比统一采用原生 UTC 文本拼接，避免依赖会话时区，也避免 `to_char` 格式串踩静态检查：
     ```sql
     (last_health_check_at AT TIME ZONE 'UTC')::text || '+00'
     ```
   - 既保留 SQL `NULL` 与完整微秒精度，又能直接回转 `::timestamptz`，在 `UTC` 与 `Asia/Shanghai` 双会话时区下表现完全一致。
4. **补「真库交错用例」守卫**：
   - 专门写一条在真实 Postgres 上运行的集成测试：先拿快照 → 中间真实执行 `advanceInboundCursor` 改无关列并推进 `updated_at` → 再执行 `persistDiscoveredDkimAuth` → 断言业务写回成功且 `inbound_last_uid` 未回滚；同时在 `UTC` 和 `Asia/Shanghai` 两个 `TZ` 下跑通。

## 判据

任何跨越网络 I/O（耗时数秒及以上）的异步任务写回数据库时，只要 `UPDATE ... WHERE` 的 CAS 条件里出现整行共享的 `updated_at`（或整行 `version`），立刻反问一句：**「同一张表还有哪些后台定时任务或并发路径会改无关列并顺手刷新它？」** 只要存在哪怕一个，这就是真环境必现的静默丢写雷——把 CAS 下沉到子域专属列，并补一条中间穿插无关更新的真库交错测试。
