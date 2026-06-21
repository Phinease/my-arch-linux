# 桌面架构:ML4W Dotfiles

> 本机桌面不是从零搭的,而是基于 **ML4W dotfiles** 框架。理解它的分层结构是维护/恢复的关键。

## 基座

- **框架**:ML4W (My Linux for Work) dotfiles **2.9.9.5 (stable)**
- **位置**:`~/.mydotfiles/com.ml4w.dotfiles.stable/`(约 104 MB)
- **性质**:解压安装的目录(**非 git 仓库**),通过 `dotinst`(JSON 配置 `config.dotinst`)安装
- **本仓库不收录此基座** —— 它体量大、可从上游重装。这里只记录版本与安装方式。

### 重装基座
ML4W 提供安装器(setup script);重装后再用本仓库 `config/` 覆盖个人定制即可。
官方:https://github.com/mylinuxforwork/dotfiles

## 三层结构

本机配置是**分层叠加**的,维护时要分清每一层:

```
第 1 层  ML4W 基座(符号链接源)   ~/.mydotfiles/com.ml4w.dotfiles.stable/.config/*
   ↓ 符号链接
第 2 层  ~/.config/* 大多是软链 → 指向基座
   ↓ 用户就地编辑 / 真实文件覆盖
第 3 层  个人定制(本仓库 config/ 备份的就是这一层)
   +
自动生成 matugen 配色文件(随壁纸再生,不备份)
```

### 符号链接 vs 真实文件
- **符号链接进基座**(改它=改基座副本):`hypr/`、`waybar/`、`nwg-dock-hyprland/`、`rofi/`、`swaync/`、`wlogout/`、`matugen/`、`waypaper/`、`ml4w/`、`nvim/`、`kitty/`、`gtk-3.0/`、`gtk-4.0/` 等约 25 个。
- **真实文件/目录(用户独立创建,覆盖基座)**:`yazi/`、`nnn/`、`fcitx5/`、`starship.toml`。
- **被就地编辑过的链接目标**(本仓库已 `cp -L` 取真实内容):
  `hypr/conf/custom.conf`、`monitor.conf`、`cursor.conf`、`keybindings/default.conf`、`layouts/default.conf`、`environments/default.conf`。

> 覆盖法则:想盖掉基座某配置,在同位置放一个真实文件即可(yazi/nnn/fcitx5/starship 就是这么做的)。

## matugen 配色管线(全局主题来源)

改壁纸时,整套桌面会自动重新配色:

```
换壁纸 (waypaper, backend=hyprpaper)
  → post_command: ~/.config/hypr/scripts/wallpaper.sh
  → matugen 从壁纸提取色板
  → 按模板重新生成 15+ 应用的配色文件:
      hypr/colors.conf, waybar/colors.css, nwg-dock/colors.css,
      wlogout/colors.css, swaync/colors.css, rofi/colors.rasi,
      kitty/colors-matugen.conf, gtk-{3,4}.0/colors.css, ohmyposh ...
  → 后置钩子: pkill -SIGUSR1 kitty(重载终端配色)+ hyprctl reload
```

> **这些 `colors.*` 文件是自动生成物,会随壁纸再生,因此本仓库不备份。**

## 各组件角色

| 组件 | 包 | 角色 |
|------|-----|------|
| **Hyprland** | hyprland | Wayland 平铺合成器(窗口管理核心) |
| **Waybar** | (waybar) | 顶部状态栏;`modules.json` 定义模块,主题 glass/modern/transparent |
| **nwg-dock-hyprland** | nwg-dock-hyprland | 底部 dock;主题由 `~/.config/ml4w/settings/dock-theme` 控制(默认 modern) |
| **SwayNC** | swaync | 通知中心 |
| **Rofi** | rofi | 应用启动器 / 剪贴板 / 截图 / 主题选择菜单(多套 `config-*.rasi`) |
| **wlogout** | wlogout | 注销/关机/重启菜单 |
| **hyprlock / hypridle** | hyprlock/hypridle | 锁屏 / 空闲管理 |
| **hyprpaper** | hyprpaper | 壁纸后端(waypaper 调用) |
| **matugen** | matugen | 从壁纸生成全局配色 |
| **kitty** | kitty | 终端(JetBrainsMono Nerd Font,背景透明 0.7,配色随 matugen) |

## dock 行为开关(ML4W settings 文件)

`~/.config/ml4w/settings/` 下用"文件是否存在"当开关:
- `dock-disabled`(存在=禁用 dock)
- `dock-autohide`(存在=自动隐藏)
- `dock-theme`(内容=主题名)

## 启动方式

- **无显示管理器**(无 sddm/gdm/lightdm)。
- 用户从 TTY 的 zsh 手动跑 `start-hyprland`(hyprland 包自带的二进制)启动桌面。
