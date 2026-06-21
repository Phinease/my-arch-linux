# my-arch-linux

> 我的 Arch Linux ARM(Parallels / Apple Silicon)+ Hyprland 自定义配置的**文档与备份**。
> 集中记录这台机器上所有手工定制,并快照备份关键配置文件,便于查阅、迁移与重建。

## 环境概览

| 项 | 值 |
|----|-----|
| 硬件 | Apple Silicon Mac → Parallels Desktop 26.2 虚拟机 |
| 系统 | Arch Linux **ARM**(`aarch64`),内核 7.0.13 |
| 桌面 | **Hyprland** 0.55.4(Wayland),基于 **ML4W dotfiles 2.9.9.5** |
| 终端 | kitty + zsh |
| 启动 | 无显示管理器,TTY 手动 `start-hyprland` |

## 自定义模块总览

| 模块 | 软件 | 备份的配置 | 文档 |
|------|------|-----------|------|
| 窗口管理 / 显示 | Hyprland (ML4W) | `config/hypr/conf/*` | [docs/hyprland.md](docs/hyprland.md) |
| 桌面框架 | ML4W + waybar/dock/rofi/matugen | (基座不收,仅记录) | [docs/desktop-ml4w.md](docs/desktop-ml4w.md) |
| Shell | zsh + 4 插件 | `config/zsh/.zshrc_custom` | [docs/zsh.md](docs/zsh.md) |
| 文件管理器 | yazi | `config/yazi/*` | [docs/yazi.md](docs/yazi.md) |
| 输入法 | fcitx5(双拼/自然码) | `config/fcitx5/*` | [docs/input-fcitx5.md](docs/input-fcitx5.md) |
| 终端 | kitty | `config/kitty/kitty.conf` | (见 desktop-ml4w) |
| 提示符 | starship | `config/starship.toml` | (见 zsh) |
| 系统级 | btrfs/boot/pacman/locale/服务 | (仅文档) | [docs/system.md](docs/system.md) |

## 目录结构

```
my-arch-linux/
├── README.md            # 本文件:总览 + 模块导航
├── docs/                # 每个模块的细化文档
│   ├── hyprland.md      # Hyprland 快捷键 + VM 专属修复(4K/光标/wedge/最小化)
│   ├── desktop-ml4w.md  # ML4W 分层架构 + matugen 配色管线
│   ├── zsh.md           # zsh 自定义详解(高亮/粘贴/历史/插件/代理/别名)
│   ├── yazi.md          # yazi 快捷键速查
│   ├── input-fcitx5.md  # 输入法配置
│   └── system.md        # 系统级自定义(仅文档)
├── config/              # 实际备份的自定义文件(已解析符号链接)
│   ├── hypr/conf/       # custom/monitor/cursor + keybindings/layouts/environments
│   ├── zsh/.zshrc_custom
│   ├── yazi/  fcitx5/  kitty/  starship.toml
└── packages/            # pacman -Qe / -Qm 软件包快照
```

## 设计取舍

- **只备份"自定义增量"**:104 MB 的 ML4W 基座不纳入仓库(可从上游重装),只记版本与安装方式。详见 [docs/desktop-ml4w.md](docs/desktop-ml4w.md)。
- **符号链接已解析**:`~/.config/hypr/*` 多为指向 ML4W 的软链且被就地编辑过,仓库用 `cp -L` 取真实内容。
- **自动生成物不收**:matugen 的 `colors.*` 会随壁纸再生,不备份。
- **无自动还原脚本**:文档 + 配置快照为主,恢复按文档手动执行。

## 恢复思路(概要)

1. 装好 Arch Linux ARM,按 [docs/system.md](docs/system.md) 调好 btrfs/locale/镜像/服务。
2. 安装 ML4W dotfiles(见 [docs/desktop-ml4w.md](docs/desktop-ml4w.md)),得到桌面基座。
3. 用本仓库 `config/` 覆盖个人定制文件;参照 `packages/` 补装软件。
4. 按各模块文档校验快捷键/输入法/代理等。

## ⚠️ 安全说明(public 仓库)

本仓库为公开仓库,已**刻意排除一切敏感信息**:
- 不含 GitHub token(`~/.config/gh/hosts.yml` 未收录)
- 不含 clash-verge 订阅链接/密钥(仅记录使用本地端口 7897)
- 不含 SSH 私钥、shell 历史、`.claude.json` 等
- `.zshrc_custom` 里的代理仅指向**本地回环** `127.0.0.1:7897`,非敏感

---
*文档与备份由 Claude Code 协助整理。*
