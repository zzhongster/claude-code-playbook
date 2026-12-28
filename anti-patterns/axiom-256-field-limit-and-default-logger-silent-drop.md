# 可观测性双盲区：无 Shipper 的默认 Logger 与 Axiom 256 字段上限静默裁切

## 现象

为一个 Worker 模块补齐了轻量结构化路由日志（启动快照 `upstream_core.runtime_wired` 与单次调用 `provider.call_routed`），单元测试、类型检查、ESLint、构建和产物冒烟全部通过，部署到 Staging 后却连踩两层静默盲区：

1. **第一层（整条日志消失）**：进程已经升到最新 SHA，stdout 照常打印这两条 JSON 日志，但在 Axiom 数据集里**一条也查不到**。
2. **第二层（事件在、新字段全丢）**：修好 logger 接线并重新部署后，Axiom 里终于出现了 `msg == "upstream_core.runtime_wired"`，但事件上新加的字段（`enabled_providers`、`direct_contacts.*`、`configured_driver`、`error_code`）**全为空或直接报错 `field not found`**，整行里只剩下 `msg`、`level`、`service`、`time` 等基础字段。

两层故障的共同特征是：**全程零报错、零告警、所有单测与 CI 绿灯，只在真正依赖线上日志排障时才发现看到的是一张空表。**

## 根因

1. **模块级 `defaultLogger` 不挂远端 Shipper**：
   - 组合根（`main.ts`）通过 `createAppLogger("worker")` 创建带 Axiom shipper 的 logger；
   - 子模块（`providers.ts`）为了兜底和方便单测，在模块顶层写了 `const defaultLogger = createLogger({ service: "worker" })`（仅写 stdout、不带 shipper），并把 `logger?: ProviderRuntimeLogger` 设为可选参数；
   - 组合根调用 `bootProviderRuntime({...})` 时漏传 `logger`，没有任何编译错误或运行时告警，结果新日志全进了容器 stdout、没进 Axiom；而单测里传了 `vi.fn()` mock，根本暴露不出组合根漏传。
2. **Axiom 数据集顶满 256 个用户字段上限后静默丢弃新字段**：
   - Axiom 事件数据集（Free / Starter 档及默认配额）单 dataset 最多允许 **256 个用户字段**（含嵌套对象展开后的扁平路径，如 `output.cause.stack`、`tool_status_counts.<tool>:<status>`）；
   - 一旦历史测试、错误栈展开或动态 key 把 256 个槽位吃满，Axiom **不会拒收事件**，而是把整条事件正常写入、但**静默丢弃所有未在既有 schema 中出现过的新字段名**；
   - 若验证只看 `msg == "upstream_core.runtime_wired"` 存在，就会误判为「上线验证通过」，实际核心诊断字段全被裁掉了。

## 正确做法

1. **组合根接线用静态门 + 真实 Shipper 行为测试双重钉死**：
   - 对会落到可选 `defaultLogger` 的装配函数，补静态 AST 接线门（验证组合根把 `createAppLogger(...)` 产出的 `logger` 显式传进去了，且没新造无 shipper 的 `createLogger(...)`）；
   - 行为测试至少保留一条使用真实 `createLogger({ service, shipper, destination })` + 内存 `LogShipper` 的用例，端到端断言 `shipper.log` 真实收到了目标事件与字段，而不是只测 `vi.fn()`。
2. **控制字段基数，并对关键排障日志双写到既有稳定标量字段**：
   - 避免把动态枚举/工具名/堆栈深层对象直接展平进顶层日志字段（例如 `tool_status_counts.<dynamic>` 极易吃光 256 槽位）；
   - 对关键路由/故障诊断事件，除结构化新字段外，同步将紧凑确定性摘要写入长期存在的稳定标量字段（如 `detail` 存字符串摘要、`reason` 存白名单错误码），确保即使某环境再次撞上字段上限，排障字段也不会静默归零。
3. **上线后核验必须查字段值与数据集配额，不能只看 `msg` 存在**：
   - 查 `getDatasetFields` 核对当前字段数是否接近 256 上限；
   - 顶满时先按过去 7–30 天写入数盘点 0 写入的历史死字段，通过 Axiom 控制台或带管理权限 PAT 调 `POST /v2/datasets/{dataset}/delete-fields` 批量清理并触发 vacuum；
   - 实查新入库日志行时，明确投影并核验**新字段本身非空**。

## 判据

- 看到模块内写 `const defaultLogger = createLogger(...)` 且装配入口把 `logger` 设为可选 → 立即核查组合根是否显式传入带 shipper 的 logger，并补接线门；
- 在 Axiom 里查得到 `msg` 但目标新字段查不到或报 `field not found` → 先跑 `getDatasetFields` 数用户字段数，接近/等于 256 即命中字段上限静默裁切，不要先怀疑序列化或脱敏逻辑。

## 相关

- [只靠日志/状态存在就判通过，实际核心内容为空](trust-linter-output-without-sampling.md)
