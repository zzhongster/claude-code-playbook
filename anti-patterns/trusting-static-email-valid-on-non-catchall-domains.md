# 反模式：在非 Catch-All 域名上盲信联系人库 `email_valid=true` 静态标记

> 记录时间：2026-12-27 | 场景：Val30 M-REPORT 批量邮箱报告质检（`V06 RAZ Imports`）

## 现象

对 `V06 RAZ Imports, Inc.`（官网 `www.razimports.com`，MX 为 Barracuda ESS `d317154a.ess.barracudanetworks.com`，已通过随机探针确认**非 Catch-All**）的总裁 `Cynde S.` 调用 `get_contact_emails`：

- 上游联系人库返回：`cstewart@razimports.com`，并标注 **`"email_valid": true`**；
- 但实际三方核验结果完全相反：
  1. **Snov 独立核验**：`invalid`；
  2. **易查云 `verify_email` 实时 SMTP 探针**：`invalid`（同期同域名下其余 14 位在职高管/买手均实测 `valid`，且随机探针 `zz_probe_9a1b2c@razimports.com` 为 `invalid`）；
  3. **腾讯企业邮箱真实发信实测**：秒级收到 Barracuda 网关永久退信：
     ```text
     host d317154a.ess.barracudanetworks.com[209.222.82.255] said:
     550 permanent failure for one or more recipients (cstewart@razimports.com:blocked)
     (in reply to end of DATA command)
     ```

## 根因

1. **`get_contact_emails` 返回的 `email_valid: true` 是上游联系人库的历史静态缓存标记，并非交付当下的实时 SMTP 校验**。当高管邮箱停用、对外屏蔽或更换别名后，历史库标记不会立刻失效。
2. 另一个连带触发点：**领英姓名带姓氏缩写（如 `Cynde S.`、`Kelsey R.`、`Mathilde D.`）**时，基于姓名的格式反推只能拼出 `cs@` 之类无效地址，必须进入 `get_contact_emails` 兜底——但也正因如此，拿到结果后更容易跳过 `verify_email` 直接盖上 `Verify` 戳。

## 正确做法

1. **非 Catch-All 域强制二次实时验邮**：
   - 凡经 Catch-All 探针确认为**非 Catch-All** 的企业域名，即使邮箱来自 `get_contact_emails` 且上游标注 `email_valid: true`，交付前也必须统一再跑一次 `verify_email`（仅 2 点/封）实测；
   - 只要 `verify_email` 返回 `invalid`（且域名不在已实证的 False-Invalid 白名单如 `dunelm.com` 中），一律剔除，绝不盖 `Verify`。
2. **仅 Catch-All / 抗探针域采信上游静态标记**：
   - 当域名本身为 Catch-All（探针返 `valid`）或全拒绝外部探针（探针返 `unknown`）时，才将 `get_contact_emails.email_valid == true` 作为交付依据，并清晰记录口径。
3. **关于「真实发信看退信」作为验邮手段的边界**：
   - 只对**非 Catch-All 域**有效（Catch-All 域对不存在的邮箱也不会退信）；
   - 绝不能用主力外联域名或销售主邮箱批量发探测信，高硬退信率会迅速拉低发件域名 SPF/DKIM/DMARC 信誉导致主力外联进垃圾箱；如需实测只能用隔离测试账号做极小规模抽检。
4. **姓氏缩写核心人直走兜底再验邮**：
   - 遇到 `First L.` 缩写姓名的 P1/P2 联系人，跳过盲猜格式，先调 `get_contact_emails` 拿全称邮箱，再按规则 1 在非 Catch-All 域过一遍 `verify_email`。

## 关联沉淀

- 技能固化：`~/.agents/skills/mreport-batch-factory/SKILL.md`（Stage 2 Step 5 & Step 6）
- 关联模式：`patterns/cost-first-multi-suffix-email-funnel.md`
