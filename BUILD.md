# 构建说明（ET-SSH v2.0.0）

目标：从 [backrise/EasyTier](https://github.com/backrise/EasyTier) 的 `feature/sshd` 分支源码交叉编译 `easytier-sshd`（aarch64 ELF，动态链接 Android bionic），再把它打进 Magisk 模块 zip。GitHub Actions 已经配置好全流程；本地也可以按下面步骤复现。

## 1. 版本与来源

| 组件 | 版本 | 来源 | 产物 |
|---|---|---|---|
| easytier-sshd | 2.7.0（`feature/sshd` @ `4af9868cb2a00643bf505cf1637c28b08ff768fa`，2026-10-03） | `https://github.com/backrise/EasyTier` | `bin/easytier-sshd`（单个二进制，EasyTier 核心 + 内置 SSH） |

`easytier-sshd` 不在 EasyTier 官方主干里，只存在于 `backrise/EasyTier` 的 `feature/sshd` 分支；工作流固定到上面这个 commit，保证可重复构建。最终哈希见构建产物 `SHA256SUMS`。

源码镜像：[dafeiyuba/EasyTier](https://github.com/dafeiyuba/EasyTier) 的 `feature/sshd` 分支（`b7851c4`，rebase 到上游新 main），完整仓库。CI 构建仍固定用 backrise 的 `4af9868`。

## 2. GitHub Actions 自动构建

`.github/workflows/release.yml`：

1. Checkout 本仓库；从 `module/module.prop` 读 `version=`。
2. `git clone --filter=blob:none --no-checkout https://github.com/backrise/EasyTier.git`，`git checkout --detach 4af9868…`。
3. `rustup toolchain install stable --profile minimal`，`rustup target add aarch64-linux-android`。
4. 在 runner 自带 Android SDK 的 `ndk/` 目录里找 NDK（`ANDROID_HOME` / `ANDROID_SDK_ROOT` / `/usr/local/lib/android/sdk`）。
5. 安装 `protoc`（`sudo apt-get install -y protobuf-compiler`）：EasyTier 的 `easytier-proto` 构建脚本编译 `.proto` 时需要它，缺了会报 `Could not find protoc`。
6. `cd build/easytier && bash script/build-android-sshd.sh arm64-v8a`。脚本内部执行 `cargo +stable build -p easytier --release --no-default-features --features sshd --target aarch64-linux-android --bin easytier-sshd`，把产物放到 `target/android-sshd/arm64-v8a/easytier-sshd`。
7. 复制到 `module/bin/easytier-sshd`，`file` 确认是 aarch64 ELF，然后 `python3 build.py` 打包。
8. 上传 artifact `et-ssh-<version>`（`dist/et-ssh-<version>.zip` + `dist/SHA256SUMS`）。
9. 只有推送 `v*` tag 时：校验 tag 与 `module.prop` 的 `version` 一致，用 `gh release create/upload` 发布。`workflow_dispatch` 只出 artifact，不发布 Release。

手动触发（注意用组织仓库，本地 `origin` 是个人镜像）：

```sh
gh workflow run release.yml -R dafeiyuba/ET-SSH --ref main
gh run list -R dafeiyuba/ET-SSH --limit 3
```

发新版本：改 `module/module.prop` 的 `version=`（同时加 `versionCode`）并提交，然后把工作流构建出的二进制放进 `module/bin/` 打 zip（或直接推同名 tag 让 CI 发布）：

```sh
git tag v2.0.1
git push org v2.0.1
```

## 3. 本地打包

```sh
python build.py
```

`build.py` 从 `module/module.prop` 的 `version=` 读取版本号，把 `module/` 下所有文件放在 zip 根目录（Magisk/KernelSU 标准模块结构），按白名单设置可执行位：`bin/*`、`scripts/etsshctl`、`*.sh` 为 0755，其余 0644；输出：

- `dist/et-ssh-<version>.zip`（当前为 `dist/et-ssh-v2.0.0.zip`）
- `dist/SHA256SUMS`（包内每个文件的 sha256，加 zip 自身的 sha256）
- `module/SHA256SUMS`（随包附带的二进制/脚本哈希清单）

只打包 `module/` 里的运行时文件，不包含 `_tools/`、`_testdata/`、`_sshd_ref/`、`bin/` 之外的临时目录。`module/bin/`、`module/SHA256SUMS`、`dist/` 都在 `.gitignore` 里，不进 Git。

本地自己编译（Windows / Linux 均可）：

```sh
git clone --filter=blob:none --no-checkout https://github.com/backrise/EasyTier.git
cd EasyTier && git checkout --detach 4af9868cb2a00643bf505cf1637c28b08ff768fa
rustup toolchain install stable --profile minimal && rustup target add aarch64-linux-android --toolchain stable
# 设置 ANDROID_NDK_HOME（或 ANDROID_HOME/ndk/<版本>）
bash script/build-android-sshd.sh arm64-v8a
cp target/android-sshd/arm64-v8a/easytier-sshd /path/to/et-ssh/module/bin/
cd /path/to/et-ssh && python build.py
```

编译需要 Rust stable（workspace `rust-version = "1.95"`、edition 2024）、Android NDK 和 `protoc`（`protobuf-compiler`）。

## 4. 本机离线验证

Windows 上用 BusyBox-w32 对控制器做逻辑测试（不能替代真机）：

```powershell
$env:ETSSH_MODULE_DIR = "<ws>\et-ssh\module"
$env:ETSSH_DATA_DIR = "<ws>\et-ssh\_testdata"
$env:ETSSH_BUSYBOX = "<ws>\et-ssh\_tools\busybox\busybox64.exe"
& $env:ETSSH_BUSYBOX sh "<ws>\et-ssh\module\scripts\etsshctl" init
& $env:ETSSH_BUSYBOX sh "<ws>\et-ssh\module\scripts\etsshctl" status-json
```

注意：

- `etsshctl` 开头有 root 检查（`id -u` 必须为 0）。Windows 上测逻辑时，把脚本复制一份去掉 `[ "$(id -u 2>/dev/null)" = "0" ] || die "需要 root 权限"` 这一行再跑；Android 上以 root 运行，不需要改。
- Windows 的 BusyBox 把没有 `.exe` 后缀的文件视为不可执行，所以 `start`/`restart` 会报「缺少可执行的 easytier-sshd」；`save-toml` / `save-keys` / `save-port` 会写入并随后启动失败（退出码 1），但 `et_configured`、`virtual_ip`、端口与公钥计数仍可验证。这是测试环境限制，不是 Android 上的行为。真机以 Magisk `customize.sh` 的 `chmod 0755` 为准。
