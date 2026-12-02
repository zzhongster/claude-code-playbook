# 接第三方 API 解析器前，先只读采样一条真实返回

## 一句话结论

对接外部检索/数据供应商并编写解析过滤逻辑前，先在测试环境用只读探针抓 1 条真实原始返回（含完整字段结构、长度分布与占位值）再设计解析器。**靠文档或同类供应商经验盲写解析器，哪怕单测全绿、冷审零红，上线照样可能返回 0 条。**

## 场景

- 同一业务链支持多供应商切换或降级（例如通用搜索引擎切到人物检索 API）；
- 下游有严格的确定性过滤器（如在职核验、雇主匹配、异国排除、占位图过滤）；
- 现有测试全部基于手工编写的 mock fixture，没有对照过供应商最新真实 payload。

## 为什么盲改两轮仍返回 0 条（实例对比，2026-12-02）

一个 B2B 找关键人任务在 staging 上因主搜索引擎欠费自动回退到 Exa `category: "people"`，页面实测持续返回 **0 人**：

| 轮次 | 做法 | 耗时 / 成本 | staging 实测结果 |
|---|---|---|---|
| **第 1 轮（盲改）** | 推测是域名反查 + 异常吞错，补官网反查与过滤边界 | 1 张 PR + 5 轮冷审 + 完整 CI + 部署 | 官网修通，但找人仍为 **0 人** |
| **第 2 轮（按文档盲改）** | 按 API 文档把 Google `site:` 语法换成 `category: "people"` + `includeDomains`，自造单行 LinkedIn 摘要 fixture 写满单测 | 1 张 PR + 6 轮冷审 + 完整 CI + 部署 | 全部 876 条单测与 36 项 CI 全绿，但 staging 实测仍为 **0 人** |
| **第 3 轮（5 秒只读实采）** | 在 staging 容器内发起 1 次只读 API 探测，打印原始 `title`、`text` 前 3000 字符与 `image` URL | **5 秒**发现 4 处真实契约失配，1 张 PR（3 轮冷审）一次性落地 | staging 实测 **4 秒直出 5 位真实在职采购员与高管 + 真实头像**，离职跳槽档案被精准拦截 |

### 5 秒只读采样揪出的 4 处真实契约失配（文档与脑补全猜不到）

1. **`title` 只有纯人名**：并非通用搜索常见的 `"Name - Title at Company | LinkedIn"`，导致依赖单行标题提取职位的旧解析器 100% 误杀；
2. **`text` 是规范多行 Markdown，且 `## Experience` 排在长 `## About` 后面**：`maxCharacters: 1000` 直接把所有在职经历截断丢弃；升至 `3000` 并解析 `### Role - [Company](url) (Current)` 与多职位晋升块 `### [Company](url)\n#### Role (Current)` 后立即可读；
3. **查询语法与检索模式**：Exa `people` 下 `type: "auto"` + 无引号自然语言查询比 `type: "neural"` + 引号语法召回精准得多；
4. **默认占位头像混在 `image` 字段**：无头像档案并非返回 `null`，而是返回 `static.licdn.com` 占位图 URL（真实头像在 `media.licdn.com`），不显式拦截就会把占位图落库。

## 配方

1. **只读采样优先于写解析代码**：接新供应商或发现线上「有召回但过滤后为 0」时，第一步在 staging/测试环境用只读脚本抓 1–2 条真实响应，保存脱敏后的结构骨架（保留 Markdown 层级、字段名、真实长度区间、空值与占位值形态，**严禁把真实企业名/PII 写进仓库测试**）。
2. **用真实结构骨架造虚构测试夹具**：把采样到的真实结构（例如长 `## About` 后接 `## Experience`、多职位晋升块、双 `(Current)` 跳槽档案、占位图子域）换成纯虚构人名与 `.example` 域名，固化进单元测试与对抗测试。
3. **补结构化计数日志**：在供应商返回和过滤器出口记录无敏感信息的计数（`provider`、`query_index`、`raw_hits`、`filtered_count`），一眼区分「上游真没召回」还是「下游过滤器全杀了」。
4. **切忌连续盲改**：同一条线上现象改完一轮部署仍复现时，立刻停止猜想，强制转入只读现场取证。

## 适用范围

- **适用**：接入第三方搜索/爬虫/富化 API、多供应商降级、结构化 Markdown/HTML 解析器、线上出现「单测全绿但真跑 0 命中」排查；
- **不适用**：纯内部自控契约（有 OpenAPI/Zod 强类型共享定义），或采样会触发不可逆写操作/高额扣费的场景（采样前先确认只读与费用边界）。

## 相关

- [claude-plans-codex-executes-three-sessions](claude-plans-codex-executes-three-sessions.md)：开发、冷审、测试三独立会话协作配方
- [split-config-check-from-e2e-verification](split-config-check-from-e2e-verification.md)：单测/配置绿不等于端到端通
- [../anti-patterns/schema-check-narrower-than-renderer.md](../anti-patterns/schema-check-narrower-than-renderer.md)：只按自己假设的格式写校验，不核实际输入形态
