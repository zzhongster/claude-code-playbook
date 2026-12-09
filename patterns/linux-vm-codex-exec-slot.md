# 在 Linux KVM 宿主机上增设独立 Codex 执行位 VM

## 一句话结论

在已有 CI runner 的 Linux 宿主机上扩 Codex 执行位，用**独立 Ubuntu 24.04 KVM VM + 低 CPU 权重（`shares=256`）**隔离内存与沙箱，不直接装在宿主上裸跑。装完必跑 `read-only` + `workspace-write` 真实文件读写烟雾测试——**Ubuntu 24.04 默认的 AppArmor `userns` 限制会让 `codex exec` 沙箱初始化静默失败，却照样返回 `exit=0`、`turn.completed`**。

## 场景

- 本地 Mac 执行机（如 air / mini）并发位不够，希望借用内网闲置资源（尤其是已有 KVM 和代理容器的 CI 宿主机）扩一台 Linux Codex 执行位；
- 不想为了加执行位去减少宿主机上现有的 CI runner 台数，也不想让 Codex 跑 `vitest` / `next build` 把宿主内存打爆或拖慢 CI。

## 架构与资源隔离做法（2026-12-10 实测）

1. **独立 KVM VM，不装宿主、不进无特权容器**：
   - 磁盘：从纯净 cloud image 独立 `qemu-img convert`（不挂 CI runner 的 backing file），精简扩容到 120G，互不干扰；
   - 内存：硬上限 16G，防止 `next build` / `vitest` 触发宿主 OOM 波及 CI VM；
   - CPU 权重：分配 8 vCPU，但设 `--cputune shares=256`（默认 VM 为 1024）——CI 满载时让路，CI 闲时吃满 8 核；
   - 固定内网 IP + 独立 SSH 别名：在 libvirt `default` 网络里给固定 MAC 配静态 DHCP 保留（`virsh net-update default add ip-dhcp-host ... --live --config`），本机 `~/.ssh/config` 写 `ProxyJump` + 独立 `HostKeyAlias`（防止和另一台宿主同网段 `192.168.122.0/24` 撞 `known_hosts`）。
2. **复用宿主代理，排除回环与内网**：
   - 设 `HTTP_PROXY` / `HTTPS_PROXY` 指向宿主代理容器（如 `http://192.168.122.1:7898`）；
   - 必须同步设 `NO_PROXY=localhost,127.0.0.1,::1,192.168.122.0/24`（大小写都设），否则本地 Postgres 18（`127.0.0.1:55440`）和本地服务测试会被代理劫持。
3. **运行环境与 macOS 执行机同布局**：
   - Node 22 解压到 `~/tt-exec/node22/`，`npm prefix` 设到 `~/tt-exec/npm-global/`，装同版 `pnpm` 与 `@openai/codex`；
   - Postgres 18 用 PGDG 官方源只装二进制（`systemctl disable --now postgresql` 关系统默认集群），由执行位脚本 `tt-pg.sh` 独立起在 `~/tt-exec/pg/data`（端口 `55440`）；
   - `~/.codex/config.toml` 与其他执行机对齐（模型与推理档位一致）。

## 两个实测必踩坑与解法

### 坑 1：Ubuntu 24.04 AppArmor 拦住 Codex `bwrap` 沙箱，但 `codex exec` 照样退 0

- **现象**：登录成功、模型正常响应，但跑 `codex exec -s read-only` 和 `-s workspace-write` 均返回 `exit=0`、`turn.completed`，输出却是：
  - `Unable to read README.md: sandbox initialization failed (Operation not permitted).`
  - `Unable to create smoke.txt due to a filesystem sandbox error.`
- **根因**：Ubuntu 24.04 默认开启 `kernel.apparmor_restrict_unprivileged_userns = 1`。`dmesg` 里能看到 `bwrap` 被转入 `profile="unprivileged_userns"` 后遭 `apparmor="DENIED"`（拒绝 `setpcap`、`net_admin` 及写 `/proc/<pid>/uid_map`）。
- **解法**：不要全局关掉 `apparmor_restrict_unprivileged_userns`，而是给 `/usr/bin/bwrap` 和 Codex 安装目录下的原生二进制写一份精准 AppArmor profile（`/etc/apparmor.d/codex-bwrap`），只放行 `userns`：
  ```apparmor
  abi <abi/4.0>,
  include <tunables/global>

  profile codex-bwrap /usr/bin/bwrap flags=(unconfined) {
    userns,
  }

  profile codex-cli /home/codex/tt-exec/npm-global/lib/node_modules/@openai/codex/node_modules/@openai/codex-linux-x64/vendor/x86_64-unknown-linux-musl/** flags=(unconfined) {
    userns,
  }
  ```
  执行 `sudo apparmor_parser -r /etc/apparmor.d/codex-bwrap`，先用 `bwrap --ro-bind / / /bin/true` 验通过，再重跑 `codex exec` 并**在沙箱外核实目标文件确实创建且内容匹配**。

### 坑 2：无桌面 Linux 用新 ChatGPT 账号走 `--device-auth` 被拒

- **现象**：在无头 VM 上跑 `codex login --device-auth`，新账号在授权页提示「请在 ChatGPT 安全设置中为 Codex 启用设备代码登录」。
- **解法**：无需去改安全设置，直接用 SSH 本地端口转发跑标准浏览器 OAuth 登录：
  ```bash
  ssh -o ExitOnForwardFailure=yes -L 127.0.0.1:1455:127.0.0.1:1455 <exec-alias> \
    '. ~/.tt-env; codex login'
  ```
  把打印出来的 `https://auth.openai.com/oauth/authorize?...` 链接复制到**系统常用浏览器**（Chrome / Safari，不要在 IDE 内置 webview 里点——内置 webview 无登录态且易在 OpenAI 登录页无限转圈），点「继续」后回调 `http://127.0.0.1:1455/auth/callback` 自动穿过 SSH 隧道落盘 `~/.codex/auth.json`（权限 `600`）。

## macOS 队列脚本迁 Linux 的 4 处适配

把原 macOS 队列（`tt-queue.sh` / `tt-queue-status.sh` / `tt-pg.sh`）迁到 Linux 只需 4 处兼容改动，可保持与 macOS 同源：

1. **取负载**：优先读 `/proc/loadavg` 第 1 列，否则回退 `sysctl -n vm.loadavg` 第 2 列；
2. **代理变量**：`tt-queue.sh` 改为 `HTTPS_PROXY="${HTTPS_PROXY:-...}"` 尊重各机 `config` 覆盖，并导出 `NO_PROXY`；
3. **PG 18 二进制路径**：`tt-pg.sh` 优先 `/usr/lib/postgresql/18/bin`，否则回退 `/opt/homebrew/opt/postgresql@18/bin`；
4. **裸仓接收 shallow push**：若协调机工作副本是 shallow clone，在远端裸仓设 `git config receive.shallowUpdate true` 再推送 `main`。

## 验收清单（缺一不可）

1. `codex login status` 返回 `Logged in using ChatGPT`，`~/.codex/auth.json` 权限 `600`；
2. `ssh -n` + `< /dev/null` 实跑 `codex exec -s read-only` 读出真实文件内容（防 stdin 挂起见 [ssh-codex-exec-stdin-hang](../anti-patterns/ssh-codex-exec-stdin-hang.md)）；
3. 实跑 `codex exec -s workspace-write` 创建文件，**在沙箱外**验文件存在且内容一致；
4. `tt-pg.sh ensure` 拉起独立 PG 18（55440），`tt-queue-status.sh` 显示 `alive=1`；
5. 回核宿主机内存余量、全部原有 VM 在线、`virsh schedinfo` 确认 `cpu_shares=256` 生效。

## 相关

- [claude-drives-codex-cli](claude-drives-codex-cli.md)：协调位通过 `codex exec` 和三会话队列派活
- [ssh-config-as-global-host-alias](ssh-config-as-global-host-alias.md)：把跳板机、固定 IP 和 `HostKeyAlias` 沉淀进 `~/.ssh/config`
- [ssh-codex-exec-stdin-hang](../anti-patterns/ssh-codex-exec-stdin-hang.md)：远程调 `codex exec` 必须闭合 stdin
