# 系统级自定义(仅文档)

> 按用户决定:系统级改动**只记录、不复制文件、不需要 sudo**。
> 这里登记非默认且值得记住的系统设置;VM 专属项仅作上下文一句话带过。
> 恢复时按本文手动调整即可。

## 基本信息

| 项 | 值 |
|----|-----|
| 架构 | `aarch64`(Arch Linux **ARM**,非标准 x86 Arch) |
| 内核 | `7.0.13-1-aarch64-ARCH` |
| 宿主 | Apple Silicon Mac + Parallels Desktop 26.2 |
| 主机名 | `phinease` |
| 显示栈 | Hyprland(Wayland),无 X11,无显示管理器 |

## 值得记住的非默认改动

### 文件系统(`/etc/fstab`)
- root 与 home 用 **btrfs 子卷**(`subvol=root` / `subvol=home`)
- 挂载选项:`compress=zstd`(zstd 压缩)+ `noatime`(免访问时间写入)
- `/boot` 为 vfat(EFI)
- 恢复要点:重装需正确创建 btrfs 子卷布局并启用 zstd。

### initramfs(`/etc/mkinitcpio.conf`)
- `MODULES=(btrfs vfat crc32c)` —— 内建 btrfs/EFI/校验支持
- `HOOKS=(systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)`
  —— systemd 式 hook,含 `kms`(Wayland 需要)、`sd-vconsole`
- `/etc/modprobe.d/` 无自定义。

### 引导(systemd-boot)
- `/boot/loader/loader.conf`:`timeout 5`、`default archlinux-core-main`
- 内核 cmdline:UUID 挂载 root + btrfs rootflags
- **`video=Virtual-1:3840x2160@60`** —— 4K 显示的关键(详见 `hyprland.md` 第 1 节)

### pacman(`/etc/pacman.conf` + mirrorlist)
- `ParallelDownloads = 5`
- 主镜像:**清华 TUNA**(`mirrors.tuna.tsinghua.edu.cn/archlinuxarm`),中国区加速
- 仓库:`core` / `extra` / `alarm` / `aur`
- AUR helper:**paru** 2.1.0 与 **yay** 13.0.1 均装

### 语言环境
- `/etc/locale.conf`:`LANG=en_US.UTF-8`、`LC_COLLATE=C`
- `/etc/vconsole.conf`:`KEYMAP=us`、`FONT=ter-v32n`(Terminus 32 行,高分屏 TTY 更清晰)
- 时区:`Asia/Shanghai (CST, +0800)`
- ⚠️ **NTP 未同步**(`timedatectl` 显示 System clock NOT synchronized)。需要的话:
  `sudo timedatectl set-ntp true`

### 网络
- `systemd-networkd` + `systemd-resolved`(非 NetworkManager 为主)
- `/etc/systemd/network/enp0s5-ethernet.network`:DHCP + mDNS(Parallels 虚拟网卡)

### 自定义 systemd 服务(`/etc/systemd/system/`)
| 服务 | 作用 |
|------|------|
| `docker.service` | Docker(已启用) |
| `clash-verge-service.service` | clash-verge 代理服务(以 `phinease` 运行;**订阅/密钥不在本仓库**) |
| `windowkeys.service` | 控制台键盘布局(Archboot 默认) |
| `prltoolsd.service` | Parallels guest tools(VM 专属) |

### 代理
- 命令行默认走代理:`127.0.0.1:7897`(clash-verge 本地端口),配置在 `~/.zshrc_custom`(见 `zsh.md`)。
- 系统级未设全局代理;clash-verge 作为用户/系统服务提供本地端口。

## VM 专属(仅上下文,无需备份/恢复到非 VM 机)

- **Parallels guest tools**:`prltoolsd` / `prlcc` / `prl_fsd`(共享文件夹 `/mnt/psf/*`),手动从 Parallels 安装,无 pacman 包。
- **virtio 模块**:`virtio_gpu`(显示)、`virtio_net`、`virtiofs`(共享folder)、`virtio_balloon` 等,由 hypervisor 提供。
- 4K 内核参数本质也是 VM 显示适配(见上)。

## 软件包快照
- `packages/explicit.txt` —— `pacman -Qe`(显式安装,135 包)
- `packages/aur.txt` —— `pacman -Qm`(AUR/外部,12 包)
- 参考用;按用户决定**不提供自动还原脚本**。新机可据此手动选装。
