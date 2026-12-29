# SUF

SUF（Server UFW & SSH Fortress）是一个面向 Debian/Ubuntu 小型服务器的交互式安全管理脚本。

项目地址：<https://github.com/xhpx7301/suf>

SUF 本身不是常驻服务。它只在执行命令时运行，适合资源有限的服务器。私钥始终在自己的可信电脑生成，SUF 只接收和安装公钥。

## 功能

- 一级菜单按 SSH、UFW、Fail2ban 分类并显示运行状态
- 添加 Ed25519 公钥前可选择 root/管理员账号或无管理员权限的普通账号
- 允许 root 仅通过密钥登录，禁止所有 SSH 密码和键盘交互认证
- 修改 SSH 端口，应用前校验，失败自动恢复
- 安装、配置、启用、关闭和卸载 UFW
- 放行端口、限制来源 IP/CIDR、连接限速和删除规则
- 安装、配置、停止和卸载 Fail2ban
- 修改失败次数、统计窗口和封禁时间
- 查看整体状态、监听端口和封禁信息
- SSH 与 Fail2ban 配置修改前自动备份
- 首次安装保存 Debian/Ubuntu 的安装前配置；可按可用备份恢复并卸载，逐项显示实际结果

## 支持范围

- Debian 12/13
- Ubuntu 22.04/24.04 及相近版本（systemd + OpenSSH + UFW）
- Alpine Linux（OpenRC + OpenSSH + nftables）

脚本不会修改云厂商安全组。修改 SSH 端口前，必须先在云控制台放行新端口。
安装程序会根据 `/etc/os-release` 自动选择 Debian/Ubuntu 或 Alpine 分支。Alpine 使用 nftables，不使用 UFW 和 systemd。

## 快捷安装

首次安装和后续更新都可以使用这条命令：

```bash
curl -fsSL https://raw.githubusercontent.com/xhpx7301/suf/main/setup.sh | bash
```

生产服务器如需先将脚本下载到本地再执行，可使用：

```bash
SUF_SETUP="$(mktemp)" && curl -fsSL https://raw.githubusercontent.com/xhpx7301/suf/main/setup.sh -o "$SUF_SETUP" && bash "$SUF_SETUP"
```

命令行为：

- 首次运行若未安装 Git，会在 Debian/Ubuntu 上使用 `apt-get`、在 Alpine 上使用 `apk` 自动安装。
- `$HOME/suf` 不存在：自动克隆仓库后安装。
- `$HOME/suf` 已是正确仓库：自动执行 `git pull --ff-only` 后更新安装。
- 目录不是 SUF 仓库或存在未提交修改：停止操作，不覆盖任何文件。

安装完成后会自动进入菜单。以后随时执行 `suf` 即可重新打开。

不立即打开菜单：

```bash
curl -fsSL https://raw.githubusercontent.com/xhpx7301/suf/main/setup.sh | bash -s -- --no-launch
```

`curl -fsSL ... | bash` 会直接执行下载内容；生产服务器如需审查脚本或避免直接管道执行，可使用上方的临时文件命令。

## 审查后安装

安全敏感的生产服务器建议先查看代码：

```bash
git clone --depth 1 https://github.com/xhpx7301/suf.git
cd suf
less suf
less install.sh
sudo bash ./install.sh
```

`less` 只是源码查看器，不是安装界面。按 `q` 退出后，再执行安装命令。

安装程序会：

1. 对 `suf` 执行 Bash 语法和程序身份校验。
2. 将旧版本备份到 `/var/backups/suf/installer/`。
3. 安装主程序到 `/usr/local/sbin/suf`。
4. 创建 `/usr/local/bin/suf` 命令链接。

安装后重新打开菜单：

```bash
suf
```

普通用户执行时，SUF 会通过 `sudo` 请求管理员权限，然后打开菜单。

自动化安装但不立即打开菜单：

```bash
sudo bash ./install.sh --no-launch
```

## 命令

```bash
suf                 # 打开菜单
suf menu            # 打开菜单
suf status          # 查看整体安全状态（含端口一致性检查）
suf services        # 查看运行中的服务与监听端口
suf --version       # 查看版本
suf --help          # 查看帮助
```

## 菜单结构

```text
SUF 1.2.23 - Server UFW & SSH Fortress

（1）更新 SUF 项目
（2）SSH 与密钥管理
（3）UFW 防火墙管理
（4）Fail2ban 防暴力破解
（5）查看整体安全状态
（6）安全初始化向导
（7）卸载 SUF 并按备份恢复设置
（8）查看运行服务与监听端口
（0）退出
```

二级菜单提供对应服务的安装、配置、状态和卸载操作。SUF 不提供远程卸载 OpenSSH，因为这可能立即切断服务器管理通道。

所有确认操作统一输入 `y` 或 `n`（大小写均可）；直接按 Enter 默认为 `n`，其他输入会提示重新输入。

### 一级菜单说明

| 选项 | 作用 | 适用场景 |
| --- | --- | --- |
| `1` 更新 SUF 项目 | 从 GitHub 拉取项目更新并重新安装命令。更新前会核验远程仓库地址，并拒绝覆盖有未提交修改的本地仓库。 | 日常更新 SUF，不必重复执行下载 `setup.sh` 的长命令。 |
| `2` SSH 与密钥管理 | 管理 SSH 服务、公钥、密钥登录和端口。 | 首次安装公钥、禁用密码登录或更换 SSH 端口。 |
| `3` UFW 防火墙管理 | 管理服务器本机的入站和出站防火墙规则。 | 只开放必要服务端口，例如 SSH、HTTP、HTTPS。 |
| `4` Fail2ban 防暴力破解 | 根据 SSH 失败日志自动临时封禁来源 IP。 | SSH 对公网开放时建议启用。 |
| `5` 查看整体安全状态 | 汇总 SSH、UFW、Fail2ban 的当前状态。 | 配置后检查，或排查问题前先了解现状。 |
| `6` 安全初始化向导 | 先展示密钥、SSH 端口、UFW 和 Fail2ban 的变更清单；确认后按顺序执行。新 SSH 端口和当前 SSH 端口会在启用 UFW 前自动放行。 | 新服务器且已确认全部公网服务端口时使用。 |
| `7` 卸载 SUF 并按备份恢复设置 | 先预览可恢复范围，经确认后恢复 SSH、UFW、Fail2ban 中有可靠快照的项目，并报告恢复后的状态。 | 不再使用 SUF，且希望尽可能回到安装前设置时使用。 |
| `8` 查看运行服务与监听端口 | 列出当前正在运行的 systemd 服务以及实际监听端口和公网监听候选，不直接触发修改。 | 排查服务运行状态、核对端口监听情况或确认需要放行的公网端口。 |

### SSH 与密钥管理

| 选项 | 作用与注意事项 |
| --- | --- |
| `1` 查看 SSH 状态与安全配置 | 显示实际生效的端口、root 登录策略及密码认证状态。配置后优先用它核对。 |
| `2` 安装/修复 OpenSSH 服务 | 安装并启动 OpenSSH；不会移除现有 SSH 配置。 |
| `3` 公钥管理 | 跨账号查看已安装公钥的账号、指纹和注释，添加公钥或按编号删除指定公钥。添加时可选择管理员账号或无管理员权限的普通账号；新建普通账号不设置系统密码。脚本会提示在本地生成 Ed25519 密钥并粘贴 `.pub` 公钥；私钥不得上传。删除前会二次确认；如果删除账号最后一把有效公钥，脚本会警告该账号将无法再通过 SSH 密钥登录。 |
| `4` 启用仅密钥登录 | 禁用 SSH 密码和键盘交互认证，保留当前端口。必须先在第二个终端验证密钥登录；确认输入 `y`，直接回车视为否。 |
| `5` 修改 SSH 端口 | 仅修改 SSH 端口，不改变密码或密钥认证策略。新端口默认值为 `28377`，直接按 Enter 即采用该端口。检测到主配置或其它 drop-in 存在额外 `Port` 时，会显示来源并要求确认；确认后仅保留目标端口。必须先在云安全组放行新端口，SUF 会放行对应防火墙规则；若已配置 Fail2ban，还会自动同步更新 SSH 监控端口并重载。 |
| `6` 校验并重新加载 SSH | 对配置执行语法校验后重载 SSH。适合手动修改 SSH 配置后使用。 |
| `7` 恢复最近一次 SSH 配置备份 | 还原 SUF 保存的最新 SSH 配置。恢复后仍应保持当前会话并测试新连接。 |

### UFW 防火墙管理

端口放行、来源限制、连接限速、按端口删除、编号删除和备注修改等变更操作完成一次后，会询问是否继续执行同一操作；输入 `y` 可连续处理多个端口，直接回车返回菜单。

| 选项 | 作用与注意事项 |
| --- | --- |
| `1` 查看状态 | 显示 UFW 是否启用、默认入站/出站策略和已生效规则；规则分 IPv4、IPv6 两组，并在各组内按端口升序显示，同一端口的 TCP、UDP 规则相邻。 |
| `2` 安装 UFW | 安装软件包，并默认保存 80/tcp、80/udp、443/tcp、443/udp 放行规则；不会自动开启防火墙。 |
| `3` 启用 UFW | 若 SSH 端口尚无放行规则，可选择放行所有来源（默认，推荐，同时兼容 IPv4/IPv6 与动态 IP）或仅放行当前来源 IP；若已设置来源白名单，则自动补充当前 SSH 来源防锁死；确认输入 `y`，直接回车取消。 |
| `4` 关闭 UFW | 停止执行防火墙规则，所有监听端口失去这层保护；确认输入 `y`，直接回车取消。 |
| `5` 卸载 UFW | 移除软件包但保留配置文件；确认输入 `y`，直接回车取消。以后重装仍可能读取旧规则。 |
| `6` 查看编号规则 | 分 IPv4、IPv6 两组，并在各组内按端口从小到大显示；同一端口的 TCP、UDP 规则相邻。每条规则会显示如 `[1]` 的编号，供选项 `7` 精确删除；底部命令区会根据状态显示为“已应用”或“待应用”。 |
| `7` 删除编号规则 | UFW 已启用时按方括号中的真实编号删除；UFW 未启用时按本次显示的临时编号删除已保存规则。 |
| `8` 重新加载规则 | 重新读取已保存的 UFW 规则，通常不需要重启服务器。 |
| `9` 查看 UFW 已放行端口 | 按端口从小到大列出已保存的 `allow` 和 `limit` 规则；同一端口的 TCP、UDP 规则相邻。即使 UFW 尚未启用，也可查看将在启用后生效的端口。 |
| `10` 查看实际监听端口并直接放行 | 先显示全部监听详情和“公网监听候选”，随后直接输入端口；协议默认根据该端口实际监听情况选择（仅 TCP 默认 TCP，仅 UDP 默认 UDP，两者都监听默认 TCP+UDP），也可手动改选。直接回车结束；仅本机地址 `127.0.0.1` 或 `[::1]` 的服务不能通过此菜单开放。 |
| `11` 放行指定端口 | 输入端口后选择 `1`（TCP+UDP，默认）、`2`（仅 TCP）或 `3`（仅 UDP），再输入备注；备注支持中文，直接回车使用系统默认备注。 |
| `12` 仅允许指定 IP/CIDR 访问端口 | 仅向一个 IP 或网段开放端口；SUF 会检查并要求删除同端口的广泛放行规则。检测到 Docker 时，会同时维护 `DOCKER-USER` 前置链；重复执行可添加多个白名单来源。 |
| `13` 为端口添加连接限速 | 对 TCP 新连接施加 UFW 限速，适合 SSH 等管理端口；默认显示当前实际 SSH 端口，也可输入其他 TCP 端口。不能替代密钥认证或 Fail2ban。 |
| `14` 按端口删除已放行规则（IPv4/IPv6） | 先列出当前已保存的 `allow` 和 `limit` 端口，再输入端口和协议；若涉及当前 SSH 端口会给出防锁死警告。确认输入 `y` 后删除所有匹配的 IPv4/IPv6 规则，并提示是否同步清理对应端口的 Docker 来源限制。 |
| `15` 按编号规则修改备注 | 选择 UFW 真实编号或未启用时的临时编号，修改单条规则备注；直接回车保留当前备注，备注支持中文。 |
| `16` 按端口修改备注（同时修改 TCP/UDP） | 输入端口和新备注后，更新该端口已有的 TCP、UDP 广泛放行规则；直接回车保留当前备注，备注支持中文。 |
| `17` 查看/清理 Docker 端口来源限制 | 列出 `/etc/suf/docker-source-rules.conf` 中保存的 Docker 来源限制，并支持按编号同步删除配置文件及底层 `DOCKER-USER` 规则。 |

### Fail2ban 防暴力破解

安装或配置 Fail2ban 时，SUF 会自动把当前 SSH 会话的来源 IP（含 IPv4/IPv6）加入 `ignoreip` 白名单，防止启动时扫描历史失败日志误封当前管理连接。

| 选项 | 作用与注意事项 |
| --- | --- |
| `1` 查看服务与 SSH 防护规则状态 | 以全中文显示 Fail2ban 运行状态、`sshd` jail 失败/封禁统计、当前封禁 IP 与白名单 IP。当前 SUF 只启用 SSH 防护，不会自动保护 Web、数据库等其他端口。 |
| `2` 安装并启动 Fail2ban | Debian/Ubuntu 会同时安装 `python3-systemd` 并配置 systemd 日志后端；Alpine 会确认 syslog 写入 `/var/log/messages` 并自动启用 SSH 防护。安装启动前均会自动将当前 SSH 来源 IP 加入白名单防止误封。 |
| `3` 配置/修改 SSH 防护参数 | 自动读取当前生效的 SSH 端口；可设置最大失败次数、统计窗口、首次封禁时间以及白名单 IP（默认包含回环地址和当前 SSH 来源 IP）。 |
| `4` 校验并重新加载配置 | 校验 Fail2ban 配置后重载；修改参数后使用。 |
| `5` 解封指定 IP | 先显示当前 SSH 防护状态与封禁列表，再将误封的 IPv4/IPv6 从 `sshd` jail 中移除。 |
| `6` 停止 Fail2ban | 停止服务并取消开机启动，新的暴力破解不会再被自动封禁；确认输入 `y`，直接回车取消。 |
| `7` 卸载 Fail2ban | 移除软件包但保留 `/etc/fail2ban` 配置；确认输入 `y`，直接回车取消。 |

### Alpine 分支

Alpine 分支参考 Debian 版设计提供了完整一致的交互体验：

- **SSH 与密钥管理**：与 Debian/Ubuntu 保持相同职责划分（安装公钥、启用仅密钥登录、修改 SSH 端口独立操作，默认端口 `28377`，启用仅密钥登录前自动验证完整生效配置并支持失败回滚）。
- **nftables 防火墙管理（16 项菜单）**：统一使用 `table inet suf` 同时管理 IPv4/IPv6 流量，生成的 `/etc/nftables.d/suf.nft` 支持幂等原子重载，结构化规则持久化保存在 `/etc/suf/nftables-rules.conf`（支持从旧版 `/etc/nftables.d/suf.nft` 平滑迁移）。启用前会自动备份原有 `/etc/nftables.nft` 并接管持久化入口、提示移除冲突的 Alpine 默认 `table inet filter`，避免默认规则拦截 SSH 新端口或 80/443；安装时默认预置 `80/443` TCP/UDP 规则且不自动启用防火墙；启用前会确保放行当前 SSH 端口与来源 IP；支持编号规则查看/删除、按端口删除（IPv4/IPv6）、仅允许指定 IP/CIDR 访问（含严格校验）、TCP 连接限速、按编号/按端口修改中文备注，以及从监听端口直接交互放行。变更类操作均支持连续执行，且应用前先通过 `nft -c -f` 校验。
- **Fail2ban 与中文状态展示**：主菜单与各状态视图均支持彩色中文状态（运行中/已启用/已关闭/未安装等）。Fail2ban 使用 `/var/log/messages` 文件后端（必要时自动启用 syslog 或安装 syslog-ng 并通过 `logger` 验证），安装启动即自动将当前 SSH 来源 IPv4/IPv6 加入 `ignoreip` 白名单并支持中文统计展示与参数自定义；修改 SSH 端口时自动同步 Fail2ban 监控端口。
- **运行状态与权限适配**：安装、更新与卸载脚本均兼容 Alpine 的 `doas` 与 Debian 的 `sudo`，并为 `doas` 自动保留 `SSH_CONNECTION`/`SSH_CLIENT` 环境变量；项目自更新默认使用 root 拥有的 `/usr/local/src/suf` 并在执行前校验目录归属。选择“查看运行服务与监听端口”或执行 `suf services`，可列出正在运行的 OpenRC 服务以及监听进程、协议、地址和端口；主菜单 `8` 可直接卸载 SUF 命令（保留安全配置）。UFW 与 `--restore` 恢复卸载流程仅用于 Debian/Ubuntu，不适用于 Alpine。

## 推荐操作顺序

先在自己的电脑生成密钥。Windows PowerShell：

```powershell
ssh-keygen -t ed25519 -a 100 -f "$env:USERPROFILE\.ssh\id_ed25519_suf_ai"
```

macOS/Linux 终端：

```bash
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519_suf_ai
```

按提示给私钥设置强口令。Windows 可用 `Get-Content "$env:USERPROFILE\.ssh\id_ed25519_suf_ai.pub" | Set-Clipboard` 复制公钥；macOS/Linux 可用 `cat ~/.ssh/id_ed25519_suf_ai.pub` 查看公钥。将 `id_ed25519_suf_ai.pub` 的完整内容粘贴到 SUF。没有 `.pub` 后缀的 `id_ed25519_suf_ai` 是私钥，不能上传服务器、GitHub 或聊天工具。

管理员模式下，新建的非 root sudo/doas 账号会由 SUF 使用中文提示设置本地提权密码；这个密码与 SSH 私钥口令不同。选择无管理员权限的普通账号时，SUF 会创建无系统密码账号。

1. 进入 SSH 菜单添加 Ed25519 公钥，选择管理员账号或无管理员权限的普通账号。
2. 保持原 SSH 会话，在第二个终端测试对应账号的密钥登录，并确认 `whoami` 输出为该账号名。
3. 进入 UFW 菜单，安装后启用 UFW；SUF 会为当前 SSH 连接保留管理入口。
4. 确认云安全组已放行目标 SSH 端口。
5. 返回 SSH 菜单，启用 root 仅密钥登录并禁止所有密码认证；该操作保留当前端口。
6. 如需更换端口，再单独选择“修改 SSH 端口”；默认新端口为 `28377`，直接按 Enter 即采用。
7. 保持原会话，在第三个终端测试新的 SSH 连接。
8. 进入 Fail2ban 菜单，安装并配置 SSH 防护规则。
9. 新连接确认正常后，删除不需要的旧 UFW SSH 规则。

## 更新

在一级菜单选择“（1）更新 SUF 项目”即可从 GitHub 拉取更新并重新安装。该操作会保留当前已安装版本的备份，并在本地仓库有未提交修改时停止，避免覆盖手动改动。

也可以在仓库目录检查变更后手动重新安装：

```bash
git pull --ff-only
git diff HEAD@{1} -- suf install.sh
sudo bash ./install.sh --no-launch
```

安装程序会先备份当前已安装版本。

## 卸载 SUF

仅删除 SUF 命令、保留安全配置：

```bash
sudo bash ./uninstall.sh
```

按备份恢复后卸载（Debian/Ubuntu），也可在一级菜单选择 `7`：

```bash
sudo bash ./uninstall.sh --restore
```

全新安装且没有旧 SUF 备份时，会将 SSH、UFW 和 SUF 的 Fail2ban jail 及服务状态保存到 `/var/backups/suf/original-state`，后续更新不会覆盖。恢复前会显示每项的备份来源；恢复后会显示 SSH 生效配置、UFW 状态与已保存规则、Fail2ban 状态。恢复 SSH 后必须保持当前会话，并从新终端验证登录。卸载前的当前配置也会另存到 `/var/backups/suf/uninstall-*`，备份不会随卸载删除。

从旧版本更新的服务器没有安装前的 UFW、Fail2ban 快照，因此这两项会保留现状并明确提示；SSH 如有 SUF 的最早操作前备份，可按该备份恢复。恢复流程不会声称无法验证的项目已回到安装前状态。已安装的公钥、新建的账号、Docker 运行时来源规则及软件包不会自动移除；请根据最终结果单独核对。输入 `n` 或直接按 Enter 会取消卸载。

## 配置与备份位置

```text
/usr/local/sbin/suf
/usr/local/bin/suf -> /usr/local/sbin/suf
/usr/local/sbin/suf-uninstall
/var/backups/suf/original-state（首次安装的配置快照）
/etc/ssh/sshd_config.d/00-suf-hardening.conf
/etc/fail2ban/jail.d/suf.local
/etc/nftables.d/suf.nft（Alpine）
/etc/suf/nftables-rules.conf（Alpine 规则清单）
/var/backups/suf/
```

## 注意事项

- 不推荐使用 `curl URL | sudo bash`，应先下载或克隆并审查脚本。
- UFW 无法替代云安全组，两层都要正确配置。
- Docker 发布端口可能绕过部分 UFW 入站路径，需要单独审核 Docker/iptables 规则。
- “仅允许指定 IP”会检查并要求删除同端口的广泛 `allow` 或 `limit` 规则；检测到 Docker 的 `DOCKER-USER` 链时，还会按 DNAT 前的原始目标端口同步限制规则。
- Docker 发布端口必须使用 UFW 菜单中的“仅允许指定 IP/CIDR 访问端口”重新配置；仅添加 `ufw allow from ...` 不足以限制 Docker 转发流量。IPv4 和 IPv6 需要分别配置。使用 `iptables-nft` 后端时，应通过 `nft list chain ip filter DOCKER-USER`（或 `ip6 filter`）复核，而不是只看 `iptables -S`；Docker 重启后也应复核或重新执行该操作。
- 如果只配置了 IPv4 白名单，SUF 会对同一 Docker 端口的 IPv6 转发默认拒绝；如确实需要 IPv6 访问，请再单独添加 IPv6 白名单。
- Docker 来源限制会保存到 `/etc/suf/docker-source-rules.conf`；通过 SUF 菜单重新加载或启用 UFW 后，脚本会自动恢复 `DOCKER-USER` 跳转和限制规则。
- 如果前面还有 Caddy、Nginx 或其他反向代理，后端防火墙看到的来源是代理服务器 IP，而不是最终访客 IP。要限制最终访客，必须在反向代理层配置客户端 IP 白名单；仅限制 Docker 后端端口无法阻止访客通过代理域名访问。
- 默认 root 密钥直登能减少权限操作障碍，但私钥泄露会直接导致最高权限失陷，必须设置私钥口令并妥善备份。
- SUF 使用 `PermitRootLogin prohibit-password`，不会使用允许 root 密码登录的 `PermitRootLogin yes`。
- 启用、关闭或卸载防火墙，停止或卸载 Fail2ban 等操作都需要确认输入 `y`；直接回车会取消操作。
- UFW 和 Fail2ban 使用 `apt-get remove` 卸载，保留配置且不会自动执行 `autoremove`。
- 定期安装系统安全更新、检查日志并验证异地备份。

## License

MIT
