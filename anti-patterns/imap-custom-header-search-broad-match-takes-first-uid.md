# 盲信 IMAP SEARCH HEADER 精确匹配并取 `uids[0]`，别名张冠李戴且误判已发送

## 一句话结论

企业邮局的 IMAP `SEARCH HEADER` 对自定义头（如 `X-Touch2-Ref`）往往只做宽匹配或存在性匹配而非精确子串匹配；拿到候选 UID 后如果不按降序拉头做客户端精确核对而盲取 `uids[0]`，会把历史旧信的改写后 `Message-ID` 张冠李戴写成新信别名，直接导致对方回信永久归不上线程，并让 `needs_verify` 校验把未发出的信误判为已发出。

## 场景

BYO SMTP/IMAP 外联系统需要处理两类依赖 `Sent` 文件夹的流程：

1. **发件别名回读（Sent copy reconciliation）**：部分企业邮局（如阿里邮箱、腾讯企业邮等）的 SMTP 会改写出站邮件的 `Message-ID`（例如在原 ID 前拼接 16 位十六进制前缀 `<HEX+minted-id>`）。系统在出站时写入自定义引用头 `X-Touch2-Ref: <minted-id>`，随后在入站轮询前按该头回读 `Sent` 副本的真实 `Message-ID` 存作 `alias`，以便对方回信的 `In-Reply-To` / `References` 能准确归回原会话。
2. **不确定投递复核（`needs_verify`）**：SMTP `DATA` 后断连超时时，先查 `Sent` 文件夹确认是否已投递，再决定标 `sent` 还是回队重发。

## 现象与实测复现

2026-12-11 在 staging 实测 `trade-ai-sgp.com` 邮局发现，对方已回复带附件的测试邮件，但收件箱一直收不到：

- worker 日志显示 `09:28:29` 的入站轮询确实拉到了该回信（`fetched: 1, handedOff: 1`），但归并失败（`attachedReplies: 0, unhandled: 1`），随后游标推进到该 UID，回信从此不再重扫；
- 只读核查数据库与真实 IMAP `Sent Messages` 文件夹发现：
  - UID `11`（11-27 发出）：`X-Touch2-Ref: <mwyvhz8v.1.0eo35kl@trade-ai-sgp.com>` → 真实 `Message-ID: <070AFB1BEB04D44B+mwyvhz8v.1.0eo35kl@trade-ai-sgp.com>`；
  - UID `12`（12-11 发出）：`X-Touch2-Ref: <mxhua2us.1.0cxfyjw@trade-ai-sgp.com>` → 真实 `Message-ID: <B7D560D5D0ED52FC+mxhua2us.1.0cxfyjw@trade-ai-sgp.com>`；
- 用 UID `12` 的 `<mxhua2us.1.0cxfyjw@trade-ai-sgp.com>` 直接调 `client.search({ header: { "x-touch2-ref": "<mxhua2us.1.0cxfyjw@trade-ai-sgp.com>" } }, { uid: true })`，邮局返回 **`[11, 12]`**（带尖括号与剥括号均返回 `[11, 12]`）；
- 原实现拿到 `[11, 12]` 后盲取升序第一个 `uids[0]`（最老的 UID `11`），把 11-27 的旧 `Message-ID` 错写成了 12-11 新信的 `sent_copy.alias`（同理 11-27 那封错写了 11-03 的旧 ID）；
- 当收件人回复 UID `12`（`In-Reply-To: <B7D560D5D0ED52FC+mxhua2us.1.0cxfyjw@trade-ai-sgp.com>`）时，数据库里根本没有这条真实别名，归线失败且被游标永久跳过。

本地 GreenMail 等测试邮件服务器严格执行 `SEARCH HEADER` 精确子串匹配，因此单测与 GreenMail 端到端全绿，只有真实企业邮局会暴露这一问题。

## 根因

1. **把 IMAP `SEARCH` 当成精确索引**：RFC 3501 虽定义了 `HEADER <field-name> <string>` 的子串语义，但大量商业邮局对非标准 `X-*` 自定义头不做全文精确索引，可能按头名存在、域名片段或分词宽匹配返回大批历史邮件。
2. **升序盲取 `uids[0]` 且零客户端校验**：不仅别名回读会永远挑到最老那封，`needs_verify` 只要 `uids.length > 0` 就判 `found`，导致 Sent 里只要存在一封旧信，后续任何未发出的新信都可能被误判成已发送。
3. **叠加缺口**：回复邮件出站未带 `In-Reply-To` / `References` 线程头时，对方回复的 `References` 里只有最后一封的改写 ID，没有更早的历史 ID 兜底，一旦最后一封别名写错就彻底失联。

## 正确做法

1. **IMAP `SEARCH` 只当粗筛，客户端必须拉头精确核对**：
   - 按 **UID 降序（最新优先）** 分批（如每批 50 封）拉取 `{ uid: true, envelope: true, headers: ["message-id", "x-touch2-ref"] }`；
   - 解析原始邮件头（兼容折行、`Message-ID :` 冒号前空格、RFC 5322 外围嵌套注释），剥尖括号后精确比对 `Message-ID` 或 `X-Touch2-Ref`，命中才采纳该封的真实 `Message-ID`；
   - `reconcileSentCopies` 与 `findSentByMessageId` 共用同一套精确校验，并在单次连接内缓存**完整合法**的头快照，避免宽匹配重复拉取同一 UID。
2. **两路搜索共享有界预算且公平分配**：
   - `Message-ID` 与 `X-Touch2-Ref` 两路共用上限（如 500 唯一 UID），首路最多占一半（250），防止首路宽匹配耗光预算饿死第二路；
   - 任何候选超限截断、缺失合法 `headers` 响应（`undefined`/`false`）、头语法截断（如 `<a@x` 缺闭合 `>`）或同一字段出现**互异重复值**时，**不写入缓存**并标为 `incomplete`：`needs_verify` 必须保底返回 `unknown`（绝不判 `absent` 引发重发，也不判 `found` 放过未发信）。
3. **单封 `incomplete` 不得阻断整个邮箱的 INBOX 扫描**：
   - 修复时容易误把 `incomplete` 做成「直接中止本轮、不打开 INBOX」，结果一封长期缺头的 Sent 副本会把该邮箱的退信/投诉/回信全部卡死直到跌出回看窗口（例如 3 天）；
   - 正确边界是：单封 `incomplete` 在有界窗口（如 1 小时）内留待下轮重试，到期落 `alias: null` 终止，同时**照常扫描 INBOX**；落库前先按 schema 校验别名长度（如 998 字符上限），异常别名仅置空单封，不抛错回滚整批。
4. **同会话邮件回复出站补齐 `In-Reply-To` / `References`**：
   - 读取同租户同会话历史已收/已发邮件，分别校验别名与原 ID（按 RFC 5322 `dot-atom-text` 与长度上限过滤非法值，出站优先合法别名、非法别名回退原 ID），保留原始根消息在首位且不被对方偏早 `Date:` 顶掉。

## 适用范围

- 适用于：所有对接真实第三方/企业邮局（阿里邮箱、腾讯企业邮、自建 IMAP 等）做 `Sent` 副本回读、投递核验或自定义头检索的系统。
- 不适用于：完全自控、确定支持并验证过精确自定义头索引的内部邮件服务。

## 相关

- [接入第三方接口前先采样真实报文](../patterns/sample-live-third-party-payload-before-writing-parser.md)
- [两发法：第三方集成验证](../experiments/2026-09-03-two-shot-probe-third-party-integration.md)
