# ET-SSH 交接文档

最后更新：2026-12-24

## 现状

- 仓库：<https://github.com/dafeiyuba/ET-SSH>（public，只放源码，不放二进制）
- 发布：<https://github.com/dafeiyuba/ET-SSH/releases/tag/v2.0.0>
  - `et-ssh-v2.0.0.zip`（可刷入模块包）
  - `SHA256SUMS`
- 模块版本：`v2.0.0`（versionCode 2）
  - `easytier-sshd` 单进程，版本 `2.7.0`
  - 源码：<https://github.com/backrise/EasyTier> `feature/sshd` 分支，commit `4af9868cb2a00643bf505cf1637c28b08ff768fa`（2026-10-03）；源码镜像在 <https://github.com/dafeiyuba/EasyTier> `feature/sshd` 分支（`b7851c4`，rebase 到上游新 main）
  - 由 `.github/workflows/release.yml` 在 GitHub Actions 上用 stable Rust + Android NDK 交叉编译（aarch64-linux-android，动态链接 Android bionic）
- 个人镜像：`Libie123-Boop/ET-SSH`
- 状态：脚本语法、WebUI 语法、控制器离线逻辑测试通过，CI 出包；**尚未在已 root 的真机上刷入/开机实测**。

## 它怎么工作

```
电脑上的 EasyTier（TUN 或 port-forward）
        │  EasyTier 虚拟网络（默认 10.144.144.0/24）
        ▼
手机 easytier-sshd（一个进程，强制 no_tun = true + use_smoltcp = true）
        │  虚拟 IP:22 上的连接进内置 SSH 服务（russh）
        ▼
root shell ← 只认 /data/adb/etssh/.ssh/authorized_keys
```

- 手机端只有 **一个进程** `easytier-sshd`：既做 EasyTier 组网，又在内置的 SSH 服务端上应答，不再需要回环转发和第二个守护进程。
- 不建 TUN、不改系统路由（`easytier-sshd` 强制 `no_tun = true`、`use_smoltcp = true`）。
- 手机不需要开入站端口；它向外连 EasyTier 网络（默认 TCP/UDP 11010）及 peer/中转节点。
- 中转节点只做 EasyTier 转发，不需要运行 SSH，也不需要 TUN 或虚拟 IP。
- SSH 登录身份固定 `root`（easytier-sshd 的 `SshServiceConfig` 默认 user 为 root），权限即 `easytier-sshd` 进程权限。

## 文件地图

```
module/module.prop                   模块信息（v2.0.0）
module/META-INF/com/google/android/  Magisk 刷入 stub
module/customize.sh / service.sh / uninstall.sh / action.sh
module/scripts/etsshctl              唯一有 root 权限的控制器（v2）
module/webroot/index.html            单文件 WebUI（无外部资源）
module/defaults/easytier.toml        首次启动模板（占位符）
module/bin/easytier-sshd             arm64 ELF，动态链接 Android bionic（CI 编译，不进 Git）
module/licenses/EasyTier-LGPL-3.0.txt
build.py                             打包并生成 SHA256SUMS
BUILD.md / README.md / HANDOVER.md
.github/workflows/release.yml        从源码编译 easytier-sshd 并打包/发布
```

运行时可变数据全在 `/data/adb/etssh`（0700），配置、公钥、主机密钥为 0600：

```
config/easytier.toml           EasyTier 配置
config/ssh_port                SSH 端口，默认 22
.ssh/authorized_keys           允许登录的公钥
hostkeys/easytier_sshd_ed25519 SSH 主机密钥（首次启动生成）
run/easytier-sshd.pid          进程号
log/easytier-sshd.log          进程输出
log/service.log                控制器日志
```

升级模块不丢配置；卸载会清空该目录。v1 的 `run/easytier-core.pid`、`run/dropbear.pid` 会在 `stop`/`restart` 时顺带清理。

## 使用步骤

1. 在 Magisk / KernelSU / APatch 中刷入 Release 的 `et-ssh-v2.0.0.zip`，重启。
2. 打开模块 WebUI：
   - KernelSU / APatch：管理器内置 WebUI 入口；
   - Magisk：原版 Magisk 没有模块 WebUI，需要装支持 `window.ksu.exec` 的宿主（如 KsuWebUIStandalone 或 WebUI X Portable）。
3. 在 WebUI 中：
   - EasyTier：填 `network_name`、`network_secret`（换成随机值，不要用占位符）、手机固定虚拟 IP（如 `10.144.144.1`，**不带 `/24`**）、至少一个 peer URI（如 `tcp://中转:11010`）。`no_tun`/`dhcp` 不用写；只识别 `network_name`、`network_secret`、`ipv4`、`hostname`、`listeners`、`[[peer]] uri`、`[flags] tld_dns_zone`。保存时会校验并重启 easytier-sshd。
   - SSH 公钥：粘贴 OpenSSH 公钥（每行一把）。只允许公钥登录，无密码登录；清空公钥会停止服务。
   - 端口：默认 22，可改 1–65535。
4. 电脑加入同一 EasyTier 网络（network name/secret/peer 一致；TUN 配同网段虚拟 IP，或用 port-forward）。
5. 从电脑：`ssh -p <端口> root@<手机虚拟IP>`。termcp 可直接把它当普通 SSH 目标。

配置模板在 `module/defaults/easytier.toml`。占位符未改时控制器拒绝启动 easytier-sshd。

### 命令行应急

```sh
sh /data/adb/modules/etssh/scripts/etsshctl status
sh /data/adb/modules/etssh/scripts/etsshctl status-json
sh /data/adb/modules/etssh/scripts/etsshctl start
sh /data/adb/modules/etssh/scripts/etsshctl stop
sh /data/adb/modules/etssh/scripts/etsshctl restart
sh /data/adb/modules/etssh/scripts/etsshctl get-logs
```

## 已验证 / 未验证

已验证（Windows + BusyBox-w32 离线逻辑测试，不等同于 Android 运行）：

- 所有 shell 脚本 `sh -n` 通过；WebUI 的 `<script>` 通过 `node --check`；页面不含 `innerHTML` / `eval` / `document.write`。
- 控制器 `init`、`status`、`status-json`、`save-port`、`save-keys`、`save-toml` 的校验与状态输出符合预期（`et_configured=true`、`virtual_ip`、`ssh_port`、`ssh_keys`、`save-port` 的全局变量覆盖 bug 已修）。
- CI 版本：`easytier-sshd` arm64 ELF，构建日志/文件类型确认。

未验证（需要真机）：

- 在 Magisk / KernelSU / APatch 真机刷入、开机自启、进程存活与实际 SSH 登录。
- 三家管理器的 WebUI 宿主对 `window.ksu.exec` 的实际兼容。
- `easytier-sshd`（社区 fork 的实验分支）的 listen、auth、shell 环境在 Android 上的真实行为；上游文档说明进程权限即 SSH 权限。
- 公共网络下的穿透/中转稳定性与 Android 省电策略。
- 目前只有开机自启 + 手动重启，没有崩溃自动拉起的守护进程。

真机首次自检建议：

```sh
sh /data/adb/modules/etssh/scripts/etsshctl status-json
ps -A | grep -E 'easytier-sshd'
cat /data/adb/etssh/log/service.log
tail -n 50 /data/adb/etssh/log/easytier-sshd.log
```

电脑上 `ssh -vv -p 22 root@<手机虚拟IP>` 能看到公钥认证和 shell 才算通过。

## 构建与发布

- 二进制不进 Git：`module/bin/`、`module/SHA256SUMS`、`dist/` 都在 `.gitignore`。
- CI（`.github/workflows/release.yml`）：从 `backrise/EasyTier` @ `4af9868…` 编译 `easytier-sshd` → `module/bin/easytier-sshd` → `python3 build.py` → 上传 artifact `et-ssh-<version>`；推 `v*` tag 时校验版本并发布 Release。
- 手动触发用组织仓库：`gh workflow run release.yml -R dafeiyuba/ET-SSH --ref main`。本地 `gh` 默认解析到个人镜像 `Libie123-Boop/ET-SSH`，别弄混。
- 发版时把 zip 和 SHA256SUMS 上传到 GitHub Release，不要把二进制提交回 main。
- 清理后的纯源码仓库没有 `module/bin/`；从 git clone 出来的目录直接跑 `python build.py` 会提示缺少必需文件，这是预期行为。

## 安全提醒与已知限制

- `network_secret` 等同于这一层网络的准入凭据，必须强随机，不写入仓库/文档。
- `authorized_keys` 只放公钥；私钥和 GitHub 密码不进入仓库、交接文档或公开日志。
- 控制器不传 `--ssh-password`，只传 `--ssh-authorized-keys`；公钥为空时不启动。
- `easytier-sshd` 本身支持密码登录 / SFTP，但本模块没有启用密码、也没有暴露 SFTP 根目录；shell 固定 `--ssh-shell /system/bin/sh`。
- `easytier-sshd` 只接受命令行参数、不读 TOML：控制器把 `network_name`/`network_secret`/`ipv4`/`hostname`/`listeners`/`peer`/`tld_dns_zone` 转成 CLI 参数；其它 EasyTier 配置项（dhcp、rpc_portal 等）不支持。
- WebUI 运行在能执行 root 命令的宿主里，不要从来源不明的页面或宿主加载它。
- 主机密钥首次启动生成在 `/data/adb/etssh/hostkeys/easytier_sshd_ed25519`；删除后重启会重新生成，客户端会提示 host key 变化。
- v1 的 Dropbear 相关二进制、许可证、`system/etc/passwd`、`system/etc/shells` 已移除。

## 运维与未完成事项

- 首尔中转由离别这边的运维管理；服务器地址、访问密钥、网络密钥不在公开仓库中，交接时单独交接。
- 待办：真机刷入验证（最高优先）；确认 easytier-sshd 分支后续是否合并进 upstream；按需加进程守护/自启重试；真机通过后再考虑发 v2.0.1。

---

接手人只需要：仓库的 push 权限、服务器与 EasyTier 网络的单独交接信息、以及一台已 root 的 arm64 Android 真机。
