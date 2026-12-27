# 模式：批量抓关键人邮箱的 6 步省钱多后缀漏斗（2 点验证先于 10 点库查）

## 一句话结论

做批量 B2B 买家报告时，不要对全部联系人直接调 `get_contact_emails`（10 点/人）。改成 **「多后缀发现 → 按后缀独立 Catch-All 防火墙 → 多波次 2 点反推验证（命中即停、单人封顶 6 点）→ 2 人锚点识别非标/误拒域名 → 仅对核心 P1/P2 走 10 点库兜底」** 的 6 步漏斗：30 家跨 18 国实战（628 名关键人）实测**省 60.3% 邮箱积分**（2,494 点 vs 6,280 点，折合 6.8 点/有效 `Verify` 邮箱），还能捞出联系人库里压根未收录的在职买手邮箱。

## 场景

- 批量出 10–100 家海外买家邮箱报告（已有 LinkedIn Recruiter 或公开渠道拿到的在职关键人姓名 + `/in/` URL）
- 上游接口价差 5 倍：`verify_email` 仅 **2 联系人点/封**（50 封/批），`get_contact_emails` 为 **10 联系人点/人**
- 海外企业真实邮箱后缀经常**不等于官网域名**（例如官网 `betterware.com.mx` 但邮箱 `@better.com.mx`；品牌 `Motivi` 走母集团 `@miroglio.com`；印尼 `Miyako` 走平台 `@bhakti.co.id`；英国 `Maze Rattan` 同时跑 `@maze.co.uk` 和 `@mazerattan.com` 而官网 `@mazeliving.co.uk` 全失效）
- 不同国家与企业存在大量非标命名（泰国长姓截断、日本罗马音连字符、丹麦 3–4 字母工号缩写）以及 SMTP 假阳性（Catch-All）和假阴性（False-Invalid 拒探）

## 实战数据（2026-12-26/27，30 家售后验证报告，跨 18 国 628 人）

| 指标 | 朴素全量 `get_contact_emails` | 6 步省钱多后缀漏斗 | 实测差值 |
|---|---:|---:|---|
| 邮箱总积分（30 家 628 人） | 6,280 点 | **2,494 点**（`verify_email` 1,754 + 兜底 740） | **省 3,786 点（-60.3%）** |
| 有效 `Verify` 邮箱产出 | — | **367 封**（30/30 家全覆盖）+ 196 个公开职能邮 | 折合 **6.8 点/有效 Verify 邮箱** |
| 联系人库外额外捞回 | 0 | **多批命中**（如 RONA、Dohome 多名 `主页未收录` 买手） | 补齐库盲区 |
| 30 家单份全包联系人积分（含 T1/T2 电话 + 45 支 WA） | ~260+ 点/份 | **129.6 点/份**（总 3,889 点） | 严守 3 级零电话（`t3_leaks=0`） |

## 6 步漏斗设计

```text
Step 1 多后缀池发现（0 点官网/企业库 + find_emails_by_domain 扫主域/母域/国别域 + 样本<2时 2人锚点）
   ↓
Step 2 域名库现成邮箱 50封/批 verify_email（valid 锁 Verify，invalid 即剔）→ 推断每后缀 Top 1–3 格式
   ↓
Step 3 按后缀独立 Catch-All 防火墙（每后缀 1 个随机虚构探针 zz_probe_xxx@dom，2 点/后缀）
   ├── 探针 = invalid（非 Catch-All，本次 42/47 后缀通过）──→ 放行 Step 4
   └── 探针 = valid / unknown / pending ───────────────────→ 熔断反推，直转 Step 5
   ↓
Step 4 多波次渐进反推（命中即停，单人封顶 6 点）：
   • Wave A（2 点/人）：最匹配后缀 × Top 1 格式
   • Wave B（+2 点/人，仅 Wave A=invalid）：次格式 或 第二候选后缀
   • Wave C（+2 点/人，仅 P1/P2 且有明确第 3 组合）：第 3 组合
   ↓
Step 5 get_contact_emails 精准兜底（10 点/人，仅花在刀刃上）：
   • 仅覆盖 ① Catch-All/拒探/SMTP 误拒后缀的核心 P1/P2；② Wave A–C 全败的核心 P1/P2
   • P3 控费红线：只享域名匹配 + Wave A/B（2–4 点/人），不给 P3 走 10 点兜底（除非该公司 P1+P2 < 3）
   ↓
Step 6 优选合并 + 前任雇主域过滤 + 严禁伪造 Verify：
   • 优先级：已验证本企邮箱 > 已验证集团/品牌邮 > 已验证个人邮；所有 invalid 一律剔除
   • 前任雇主域防护：get_contact_emails 返回非本企后缀且非个人邮箱（如 per@eastgate.dk）时丢弃，防把跳槽前的旧公司邮箱写进新报告
```

## 实战踩出的 4 类真实陷阱与解法

1. **SMTP 假阴性（False-Invalid）会骗过纯探针逻辑**
   - 案例：`Dunelm`（`dunelm.com`）Catch-All 探针回 `invalid`，随后 34 个 `first.last@dunelm.com` 全部回 `invalid`（0/34）。但抽 2 名核心总监跑 `get_contact_emails` 锚点，直接返回 `alisha.masterson@dunelm.com (email_valid=true)` 和 `holly.whait@dunelm.com`——证明 `dunelm.com` 邮件网关把普通 SMTP RCPT 探针一律当 `invalid` 拒绝。
   - **触发规则**：某知名大企在 Wave A 出现 **0/N 全灭**（而岗位明确在职），不要傻继续猜 Wave B/C，立刻抽 2 人跑 `get_contact_emails` 锚点复核；若锚点返回同格式 `email_valid=true`，判定为 **False-Invalid 服务器**，直接把核心 8–10 名 P1/P2 送 Step 5 兜底（Dunelm 最终 10/10 命中，还顺带抓出改姓邮箱 `jharris@dunelm.com`）。

2. **2 人锚点不仅救失败域名，还能瞬间破解区域非标命名**
   - 案例（泰国长姓）：`Dohome PCL`（`dohome.co.th`）`first.last` 全挂，抽 1 批锚点返回 `hathaiphan.jan@dohome.co.th`——暴露真实格式是 **`first.last3@`**（泰国姓氏长达 12–20 字母，取前 3 位）。立刻用 2 点 `verify_email` 扫全员 `first.last3@`，只花 42 点就再捞出 4 名采购/供应链高管（其中 3 人不在联系人库内）。
   - 案例（日本汉字名）：`KARINPIA / Doshisha` 官网是 `karinpia-hp.com`，真实邮箱走 `@karinpia.com` 和母公司 `@doshisha.co.jp` 的 **`first-last`**。对领英日文汉字名（如 `出上麻紀`、`小山由美`、`山本美紗`）转罗马音走 2 点 `verify_email`，19 封命中 11 封（含生产管理担当 `maki-degami@karinpia.com`）。
   - 案例（丹麦工号缩写）：`Schou`（`schou.com`）用不可预测的 2–4 字母缩写（`ma@`、`bogu@`、`knj@`、`cbjo@`、`mgp@`、`juh@`），只对极高置信缩写试 1 轮，其余核心买手直转 Step 5，不死磕排列组合浪费点数。

3. **同公司多后缀/多格式并存，不能“测一个停全公司”**
   - `Maze Rattan`：官网 `mazeliving.co.uk` 0/13 全灭，但 `@maze.co.uk`（`carole@`、`jaco@`、`jodie@`）与 `@mazerattan.com`（`edward@`、`francoise@`、`elizabeth@`）双后缀并存且均有效。
   - `ASOS`：`first.last@asos.com` 命中 14/22，Wave B 补 `firstl@asos.com` 再中 4 名核心买手（`victoriah@`、`annabelh@` 等）。

4. **超大型企业短格式重名碰撞 + 联系人库陈旧前任邮箱**
   - 万人以上企业（Target、Kohl's、Hero MotoCorp）禁用 `first@` 盲标，优先 `first.last@` 或 Step 5 交叉确认；
   - `get_contact_emails` 按 LinkedIn 主页查库，对刚跳槽的高管经常返回**上一家公司的企业邮箱**（如 Schou 买手返回 `per@eastgate.dk`、`jeppe.holck@trademarktex.com`）。合并层必须校验企业邮箱域名 ∈ 本公司候选后缀池，不匹配且非个人邮箱的一律丢弃。

## 落地组件

- 完整技能规范与 CLI 漏斗引擎已沉淀至本地技能：
  - `/Users/zhangzhong/.agents/skills/mreport-batch-factory/SKILL.md`
  - `/Users/zhangzhong/.agents/skills/mreport-batch-factory/scripts/email_funnel.py`

## 关联

- `patterns/decision-maker-via-org-chain-and-controlled-pattern-email.md`：单家深度找人时的对照组验证基础，本模式将其扩展为多后缀、多波次、带 False-Invalid 与前任域过滤的批量漏斗
- `patterns/domain-health-check-before-contact-enrichment.md`：前置域名健康检查
- `patterns/cheap-disambiguation-before-paid-fetch.md`：同属「廉价探针先于高价付费接口」的成本控制范式
