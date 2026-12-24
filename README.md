# ET-SSH

给 Android（arm64）用的 Magisk / KernelSU / APatch 模块：**easytier-sshd 单进程**——EasyTier 无 TUN 组网 + 内置 SSH 服务端，配一个网页控制台。
不依赖 FRP、不需要在手机上开监听端口；手机上只有一个进程，SSH 直接挂在 EasyTier 虚拟 IP 上，只允许公钥登录。

> 版本：模块 `v2.0.0`；easytier-sshd 来自 [backrise/EasyTier](https://github.com/backrise/EasyTier) 的 `feature/sshd` 分支（commit `4af9868`，EasyTier `2.7.0`），由 GitHub Actions 从源码交叉编译。源码镜像放在本组织的 [dafeiyuba/EasyTier](https://github.com/dafeiyuba/EasyTier) `feature/sshd` 分支。
> 状态：代码、脚本和 WebUI 已做静态检查与控制器逻辑测试，**还没有在真机上刷入/开机实测**。首次使用请按文末自检步骤走一遍。
> 仓库只放源码；预编译的 arm64 二进制和可刷入的 zip 以 Release 附件发布。

## 它怎么工作

```
电脑上的 EasyTier（TUN 或 port-forward）
        │  EasyTier 虚拟网络（默认 10.144.144.0/24）
        ▼
手机 easytier-sshd（一个进程，强制 no_tun + smoltcp）
        │  虚拟 IP:22 上的连接进内置 SSH 服务（russh）
        ▼
root shell ← 只认 /data/adb/etssh/.ssh/authorized_keys
```

- 手机上 `easytier-sshd` 以 `no_tun = true` + `use_smoltcp = true` 运行：不建 TUN、不接管系统路由。它的虚拟 IP 上直接提供 SSH，不再转发到回环上的第二个进程。
- 公网、局域网、别的 VPN 直接碰不到 SSH；能进来的只有同一个 EasyTier 网络里的机器。
- `network_secret` 是这层网络的准入凭据。**请换成长随机串**，不要用默认占位符；能加入这个网络的人如果又拿到你的 SSH 私钥，就能拿到手机 root。
- 手机上不需要开入站端口：只有 EasyTier 的出站连接（默认 `tcp://0.0.0.0:11010` 和 `udp://0.0.0.0:11010`，以及到 peer 的连接）。
- SSH 登录身份固定为 `root`，与 `easytier-sshd` 进程权限一致（模块以 root 运行，即 root shell）。

## 包内容

```
module.prop                    模块信息
META-INF/com/google/android/   Magisk 刷入 stub（standard update-binary）
customize.sh                   安装时：设权限、初始化 /data/adb/etssh
service.sh                     开机完成后启动
uninstall.sh                   停止进程、删除 /data/adb/etssh（含主机密钥/公钥/日志）
action.sh                      管理器里点「执行」时显示状态
scripts/etsshctl               唯一有 root 权限的控制器
webroot/index.html             单文件 WebUI（无外部脚本/字体/图片）
defaults/easytier.toml         首次启动播种的配置模板
bin/easytier-sshd              arm64 ELF，动态链接 Android bionic（EasyTier + 内置 SSH）
licenses/                      第三方许可文本
```

模块目录在运行时只读；所有可变数据都在 `/data/adb/etssh`：

```
config/easytier.toml            EasyTier 配置（0600）
config/ssh_port                 SSH 端口，默认 22
.ssh/authorized_keys            允许登录的公钥（0600）
hostkeys/easytier_sshd_ed25519  SSH 主机密钥，首次启动生成
run/easytier-sshd.pid           进程号
log/easytier-sshd.log           进程输出
log/service.log                 控制器日志
```

升级/覆盖安装模块不会丢配置；卸载会清空 `/data/adb/etssh`。旧版（v1，Dropbear + EasyTier 两进程）的 pid 文件会在 `stop`/`restart` 时顺带清理。

## 安装

1. 支持 **aarch64（arm64）** 的 Android 设备，已 root（Magisk、KernelSU 或 APatch 任选）。32 位系统不要装，二进制无法运行。
2. 从 Releases 下载 `et-ssh-v2.0.0.zip`，在管理器里刷入，然后重启。
3. 打开模块 WebUI：
   - KernelSU / APatch：管理器内置 WebUI；
   - Magisk：原版 Magisk 没有模块 WebUI，需装能执行 `window.ksu.exec` 的宿主（如 KsuWebUIStandalone 或 WebUI X Portable），从那里打开本模块的网页。
4. 在 WebUI 里填三块内容：
   - **EasyTier**：`network_name`、`network_secret`（≥8 位强随机）、`ipv4`（手机的固定虚拟 IP，如 `10.144.144.1`，**不要带 /24**）、至少一个 `[[peer]] uri`（中继或已监听端口的电脑，如 `tcp://1.2.3.4:11010`）。控制器只读这几个字段（外加 `hostname`、`listeners`、`[flags] tld_dns_zone`），其它字段会被忽略；`no_tun` / `dhcp` 不用写。点保存，会校验并重启 easytier-sshd。
   - **SSH 公钥**：粘贴 OpenSSH 公钥（`ssh-ed25519 ...`、`ssh-rsa ...` 或 `ecdsa-sha2-nistp256/384/521 ...`，每行一把）。只认公钥，没有密码登录。保存后自动重启；清空全部公钥会停止服务。
   - **端口**（可选）：默认 22，范围 1–65535；保存后重启。
5. 电脑上装 EasyTier（同版本协议，建议用支持 sshd 的同一构建或更新的正式版），加入同一网络（`network_name`、`network_secret`、相同 peer；开启 TUN 并给电脑分配同网段虚拟 IP，如 `10.144.144.2/24`，或用官方支持的 port-forward 方式）。
6. 从电脑连：

```sh
ssh -p 22 root@10.144.144.1
# 端口改过就换成新端口
```

termcp 侧直接把这个地址当作普通 SSH 目标即可；手机端不需要跑 termcp-relay。

### WebUI 不可用时

用 adb 或终端（root）：

```sh
sh /data/adb/modules/etssh/scripts/etsshctl status
sh /data/adb/modules/etssh/scripts/etsshctl status-json
sh /data/adb/modules/etssh/scripts/etsshctl start
sh /data/adb/modules/etssh/scripts/etsshctl stop
sh /data/adb/modules/etssh/scripts/etsshctl restart
sh /data/adb/modules/etssh/scripts/etsshctl get-logs
```

修改文件（`config/easytier.toml`、`.ssh/authorized_keys`、`config/ssh_port`）后执行 `restart`。

### 默认配置要点

首次启动播种的 `defaults/easytier.toml` 里：

```toml
instance_name = "etssh-phone"
hostname = "etssh-phone"
ipv4 = "10.144.144.1"

listeners = [
  "tcp://0.0.0.0:11010",
  "udp://0.0.0.0:11010",
]

[network_identity]
network_name = "CHANGE_ME_NETWORK"
network_secret = "CHANGE_ME_SECRET"

[[peer]]
uri = "tcp://YOUR_RELAY:11010"

[flags]
tld_dns_zone = "et.net."
```

以上占位符会被控制器拒绝，所以**未配置前 easytier-sshd 不会启动**。`easytier-sshd` 只接受命令行参数（不读配置文件），这些字段由 `etsshctl` 转成 `--network-name`、`--network-secret`、`--ipv4 <ip>/24`、`--hostname`、`--listener`、`--peer`、`--tld-dns-zone` 等参数；Docker 式复杂配置项不支持。

## 安全设计

- **没有密码认证**：控制器不传 `--ssh-password`，只传 `--ssh-authorized-keys`；`easytier-sshd` 自己的密码登录也就没有被启用。只读 `.ssh/authorized_keys`。
- **没有默认公钥**：公钥文件初始为空；为空时控制器直接跳过 easytier-sshd 启动。
- **命令注入面收窄**：WebUI 只调用固定子命令；配置与公钥先经浏览器 `UTF-8 → base64` 传给控制器，脚本只对 base64 做校验/解码，不把用户输入拼进 shell。页面的动态文本只用 `textContent`，不用 `innerHTML`。
- **数据权限**：数据目录 0700，配置/公钥/私钥 0600；模块文件安装后只读。
- **WebUI 权限说明**：WebUI 运行在一个能执行 root 命令的宿主容器里，页面通过 `window.ksu.exec` 调用控制器；这等于信任该宿主和模块本身。不要从来源不明的网页/宿主加载这份 HTML。
- **主机密钥**：首次启动 `easytier-sshd` 时生成 ed25519 主机密钥，存在 `hostkeys/easytier_sshd_ed25519`（或 `--ssh-host-key-seed` 派生）；删除 `hostkeys/` 可在重启后重新生成（客户端会看到 host key 变化）。
- `easytier-sshd` 本身支持密码、SFTP 等能力，但本模块没有启用密码，也没有在 WebUI 里暴露 SFTP 根目录与 shell 路径（固定 `--ssh-shell /system/bin/sh`）。需要 SFTP 需自行修改控制器参数。
- 第三方许可：EasyTier（含 easytier-sshd）为 LGPL-3.0（`module/licenses/EasyTier-LGPL-3.0.txt`）；SSH 实现用到的 rust 依赖许可见其各自仓库（编译产物里不含 Dropbear 代码，Dropbear 许可已移除）。

## 与 v1 相比改了什么

- 从 **EasyTier(v2.6.4) + Dropbear 两个进程**改为 **easytier-sshd 单进程**：一个进程同时做虚拟网络（no_tun + smoltcp）和 SSH 服务端（russh）。
- 不再需要 `easytier-cli`、`dropbear`、`dropbearkey` 三个二进制；不再覆盖 `system/etc/passwd`、`system/etc/shells`。
- 控制器 `etsshctl` 重写：校验 TOML 后转成 easytier-sshd 的 CLI 参数；保留原有 WebUI 命令接口（`status-json` 等）与数据目录布局。
- v1 遗留的 `dropbear.log`、`easytier.log`、`hostkeys/dropbear_ed25519_host_key` 不再使用。
- 构建改为 GitHub Actions 里用 stable Rust + Android NDK 从 `backrise/EasyTier` 源码编译 `easytier-sshd`。

## 已验证 / 未验证

已验证（Windows + BusyBox-w32 做的离线测试，不等同于安卓运行）：

- 所有 shell 脚本 `sh -n` 通过；WebUI 的 `<script>` 用 `node --check` 通过；页面不含 `innerHTML`/`eval`/`document.write`；
- 控制器 `init`、`status`、`status-json`、`save-port`（含 99999 / 非数字拒绝）、`save-keys`（非法类型/短 blob 拒绝，合法 ed25519 条目保存并计数，清空后 SSH 停止）、`save-toml`（占位符/短 secret 拒绝；合法配置接受并写入，状态显示 `et_configured=true`、`virtual_ip` 正确）均按预期；
- 二进制为 aarch64 ELF，动态链接 Android bionic（`/system/bin/linker64`，依赖 `libdl.so`、`libm.so`、`libc.so`）；SHA256 见 `SHA256SUMS`。

未验证（需要真机）：

- 真实 Android 上刷入/开机自动启动；easytier-sshd 进程存活检查、虚拟 IP 监听、实际 SSH 登录。
- Magisk/KernelSU/APatch 三家实际 WebUI 宿主对 `window.ksu.exec` 的兼容性（页面已按官方常见回调与 Promise 两种返回形式适配，但仍需实机点一遍）。
- 手机在公共网络下，EasyTier 打洞/中继与 Android 省电策略的长期稳定性。
- `easytier-sshd` 本身还处在社区 fork 的实验分支上；upstream 行为（listen、auth、shell 环境）需要真机确认。
- 守护策略：目前只做「开机自动启动 + WebUI 手动重启」，没有崩溃自动拉起的守护进程；进程如果意外退出，需要手动 `restart` 或重启手机。

真机首次自检建议：

```sh
# 手机上（root shell）
sh /data/adb/modules/etssh/scripts/etsshctl status-json
ps -A | grep -E 'easytier-sshd'
cat /data/adb/etssh/log/service.log
tail -n 50 /data/adb/etssh/log/easytier-sshd.log
```

电脑上 `ssh -vv -p 22 root@10.144.144.1` 能看到公钥认证与 shell 才算通过。

## 故障排查

| 现象 | 检查 |
|---|---|
| WebUI 显示「需要能执行 root 命令的 WebUI 宿主」 | 用支持 WebUI 的管理器打开，不要用普通浏览器直接开这个 HTML 文件 |
| 状态「已停止（配置未通过检查）」 | 占位符没改、`network_secret` 太短、`ipv4` 带 `/24`、没有有效 `[[peer]]` uri；看 `service.log` 的报错 |
| 状态「未启动（还没有配置 SSH 公钥）」 | 先填公钥；公钥为空时不会启动 |
| easytier-sshd 启动后马上退出 | `log/easytier-sshd.log`；端口被占、虚拟 IP 冲突、peer 不可达 |
| 电脑连不上 `虚拟IP:22` | 先确认电脑和手机在同一个 EasyTier 网络且互相可见；确认手机 `ipv4` 是静态值、SSH 端口；确认 easytier-sshd 进程活着 |
| `Permission denied (publickey)` | 公钥格式是否 OpenSSH 一行；是否误贴了 `.pub` 之外带私钥的内容；`authorized_keys` 是否被清空 |
| 手机重启后没起来 | 看 `log/service.log`；确认 `sys.boot_completed` 正常、管理器允许模块服务运行、电池优化未杀 |

## 构建与交接

交接说明见 [HANDOVER.md](HANDOVER.md)；构建见 [BUILD.md](BUILD.md)。打包脚本：`python build.py`，按 `module/module.prop` 的版本生成 `dist/et-ssh-<version>.zip` 和 `SHA256SUMS`。仓库里的 `.github/workflows/release.yml` 会从 `backrise/EasyTier` 的固定 commit 编译 `easytier-sshd`，再打包；推送 `v*` tag 时自动发布 GitHub Release，`workflow_dispatch` 只上传 artifact。

## 第三方与许可

- [backrise/EasyTier](https://github.com/backrise/EasyTier) `feature/sshd`（commit `4af9868cb2a00643bf505cf1637c28b08ff768fa`，version 2.7.0），LGPL-3.0；`easytier-sshd` 由本仓库 CI 从源码交叉编译，未修改。同一份改动的源码镜像在 [dafeiyuba/EasyTier](https://github.com/dafeiyuba/EasyTier) `feature/sshd`（`b7851c4`，rebase 到上游新 main）。许可全文在 `module/licenses/EasyTier-LGPL-3.0.txt`。
- [Dropbear](https://github.com/mkj/dropbear) 已移除（v1.0.0 及之前用过）。
- 模块脚本、WebUI 与文档由阿岚为离别编写，MIT License（见 `LICENSE`）。
