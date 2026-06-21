# Hyprland 快捷键速查表

> SUPER 键 = ALT 键 (在 Parallels 虚拟机中)

---

## 应用程序

| 快捷键 | 功能 |
|--------|------|
| `SUPER + Enter` | 打开终端 |
| `SUPER + B` | 打开浏览器 |
| `SUPER + E` | 打开文件管理器 |
| `SUPER + SHIFT + E` | 打开表情选择器 |
| `SUPER + SHIFT + C` | 打开计算器 |

---

## 文件管理器 (yazi)

> `SUPER + E` 打开的是 **yazi**(`kitty -e yazi`),不是 nnn。
> 复制路径用 yazi 自己的键,**不是** nnn 的 `Ctrl+Y`。

| 按键 | 功能 |
|------|------|
| `c` 然后 `c` | **复制完整绝对路径**(拖给 Claude / 粘贴用) |
| `c` 然后 `d` | 复制所在目录路径 |
| `c` 然后 `f` | 仅复制文件名 |
| `c` 然后 `n` | 复制文件名(不含扩展名) |
| `y` | yank(复制文件本身,用于粘贴文件,≠ 复制路径) |

- 复制后用 `wl-paste` 可在终端验证内容。
- 依赖 `wl-clipboard`(已装),yazi 自动调用 `wl-copy`。

---

## 显示控制

| 快捷键 | 功能 |
|--------|------|
| `SUPER + SHIFT + 滚轮上` | 放大显示 |
| `SUPER + SHIFT + 滚轮下` | 缩小显示 |
| `SUPER + SHIFT + Z` | 重置显示缩放 |

---

## 窗口管理

| 快捷键 | 功能 |
|--------|------|
| `SUPER + Q` | 关闭当前窗口 |
| `SUPER + SHIFT + Q` | 退出程序所有实例 |
| `SUPER + F` | 全屏 |
| `SUPER + M` | 最大化窗口 |
| `SUPER + T` | 切换浮动模式 |
| `SUPER + SHIFT + T` | 所有窗口浮动模式 |
| `SUPER + J` | 切换分割方向 |
| `SUPER + K` | 交换分割 |
| `SUPER + G` | 切换窗口组 |
| `SUPER + H` | **最小化**:把当前窗口藏进暂存区(scratchpad) |
| `` SUPER + ` `` (反引号) | 呼出/收起暂存区(查看并取回被藏起的窗口) |

> **关于"最小化到 dock"**:Hyprland 是平铺合成器,没有传统的最小化到任务栏/dock。
> 上面这组用 **特殊工作区(scratchpad)** 实现等效效果:
> `SUPER + H` 让窗口消失(焦点不跟随),`` SUPER + ` `` 把暂存区作为浮层叫出来,
> 选中窗口后再按一次同键收起,或用 `SUPER + H` 把它放回普通工作区。

### 窗口焦点移动

| 快捷键 | 功能 |
|--------|------|
| `SUPER + ←` | 焦点左移 |
| `SUPER + →` | 焦点右移 |
| `SUPER + ↑` | 焦点上移 |
| `SUPER + ↓` | 焦点下移 |
| `ALT + Tab` | 循环切换窗口 |

### 窗口大小调整

| 快捷键 | 功能 |
|--------|------|
| `SUPER + SHIFT + →` | 增加宽度 |
| `SUPER + SHIFT + ←` | 减少宽度 |
| `SUPER + SHIFT + ↓` | 增加高度 |
| `SUPER + SHIFT + ↑` | 减少高度 |

### 窗口交换 (使用双ALT)

| 快捷键 | 功能 |
|--------|------|
| `SUPER + ALT + ←` | 与左侧窗口交换 |
| `SUPER + ALT + →` | 与右侧窗口交换 |
| `SUPER + ALT + ↑` | 与上方窗口交换 |
| `SUPER + ALT + ↓` | 与下方窗口交换 |

### 鼠标操作

| 快捷键 | 功能 |
|--------|------|
| `SUPER + 左键拖动` | 移动窗口 |
| `SUPER + 右键拖动` | 调整窗口大小 |

---

## 系统操作

| 快捷键 | 功能 |
|--------|------|
| `SUPER + SHIFT + F5` | 重载 Hyprland 配置 |
| `SUPER + SHIFT + R` | 加载配置文件 |
| `SUPER + SHIFT + A` | 切换动画 |
| `SUPER + SHIFT + Escape` | 打开 wlogout (注销菜单) |
| `SUPER + SHIFT + L` | 锁定屏幕 |
| `SUPER + SHIFT + H` | Hyprshade 色温调节 |
| `SUPER + ALT + G` | 切换游戏模式 |

---

## 截图

| 快捷键 | 功能 |
|--------|------|
| `SUPER + PrintScreen` | 截图 |
| `SUPER + ALT + F` | 即时全屏截图 |
| `SUPER + ALT + S` | 即时区域截图 |

---

## 壁纸

| 快捷键 | 功能 |
|--------|------|
| `SUPER + SHIFT + W` | 随机更换壁纸 |
| `SUPER + SHIFT + P` | 打开壁纸选择器 |
| `SUPER + ALT + W` | 启动壁纸自动切换 |

---

## 启动器与设置

| 快捷键 | 功能 |
|--------|------|
| `SUPER + SHIFT + Enter` | 打开应用启动器 |
| `SUPER + SHIFT + K` | 显示快捷键帮助 |
| `SUPER + V` | 打开剪贴板管理器 |
| `SUPER + SHIFT + F1` | 切换 Waybar 显示 |
| `SUPER + SHIFT + B` | 重载 Waybar |
| `SUPER + SHIFT + F2` | Waybar 主题切换器 |
| `SUPER + SHIFT + F3` | ML4W 设置应用 |
| `CTRL + Tab` | 窗口选择菜单 |
| `CTRL + ALT + T` | 主题选择 |

---

## Sidepad 侧边栏

| 快捷键 | 功能 |
|--------|------|
| `SUPER + S` | 初始化 Sidepad |
| `SUPER + SHIFT + S` | 选择 Sidepad |
| `SUPER + SHIFT + ]` | 打开 Sidepad |
| `SUPER + SHIFT + [` | 关闭 Sidepad |

---

## 工作区

### 切换工作区

| 快捷键 | 功能 |
|--------|------|
| `SUPER + 1-0` | 切换到工作区 1-10 |
| `SUPER + Tab` | 下一个工作区 |
| `SUPER + SHIFT + Tab` | 上一个工作区 |
| `SUPER + 滚轮` | 切换工作区 |
| `SUPER + SHIFT + \`` | 跳转到空工作区 |

### 移动当前窗口到工作区

| 快捷键 | 功能 |
|--------|------|
| `SUPER + SHIFT + 1-0` | 移动窗口到工作区 1-10 |

### 移动所有窗口到工作区

| 快捷键 | 功能 |
|--------|------|
| `SUPER + ALT + 1-0` | 移动所有窗口到工作区 1-10 |

---

## 功能键 (Fn)

| 快捷键 | 功能 |
|--------|------|
| `亮度+` | 增加亮度 10% |
| `亮度-` | 减少亮度 10% |
| `音量+` | 增加音量 5% |
| `音量-` | 减少音量 5% |
| `静音键` | 切换静音 |
| `播放键` | 播放/暂停 |
| `下一曲` | 下一首 |
| `上一曲` | 上一首 |
| `麦克风静音` | 切换麦克风 |
| `计算器键` | 打开计算器 |
| `锁定键` | 锁定屏幕 |
| `工具键` | ML4W 设置 |

### 键盘背光

| 快捷键 | 功能 |
|--------|------|
| `code:238` | 增加键盘背光 |
| `code:237` | 减少键盘背光 |

---

## 快捷键变更说明

原来使用 `SUPER + CTRL` 的快捷键已更改,以避免与 Mac 主机系统快捷键冲突:

| 原快捷键 | 新快捷键 | 功能 |
|----------|----------|------|
| `SUPER + CTRL + E` | `SUPER + SHIFT + E` | 表情选择器 |
| `SUPER + CTRL + C` | `SUPER + SHIFT + C` | 计算器 |
| `SUPER + CTRL + R` | `SUPER + SHIFT + F5` | 重载配置 |
| `SUPER + CTRL + Q` | `SUPER + SHIFT + Escape` | 注销菜单 |
| `SUPER + CTRL + W` | `SUPER + SHIFT + P` | 壁纸选择器 |
| `SUPER + CTRL + Enter` | `SUPER + SHIFT + Enter` | 应用启动器 |
| `SUPER + CTRL + K` | `SUPER + SHIFT + K` | 快捷键帮助 |
| `SUPER + CTRL + B` | `SUPER + SHIFT + F1` | 切换 Waybar |
| `SUPER + CTRL + T` | `SUPER + SHIFT + F2` | 主题切换器 |
| `SUPER + CTRL + S` | `SUPER + SHIFT + F3` | ML4W 设置 |
| `SUPER + CTRL + L` | `SUPER + SHIFT + L` | 锁屏 |
| `SUPER + CTRL + →` | `SUPER + SHIFT + ]` | 打开 Sidepad |
| `SUPER + CTRL + ←` | `SUPER + SHIFT + [` | 关闭 Sidepad |
| `SUPER + CTRL + ↓` | `SUPER + SHIFT + \`` | 空工作区 |
| `SUPER + CTRL + 1-0` | `SUPER + ALT + 1-0` | 移动所有窗口 |

---

## 🔧 虚拟机专属自定义修复(本机特有)

> 本机是 Apple Silicon Mac + Parallels 里的 Arch Linux ARM。以下是为这套环境做的关键修复,
> 对应配置文件已备份在仓库 `config/hypr/conf/` 下。

### 1. 4K 显示(显示问题的最终解法)
- **现象**:纯命令行(进 Hyprland 前)是 4K,进 Hyprland 后掉分辨率;运行时改分辨率永远到不了 4K 还会劣化。
- **根因**:瓶颈不在 Parallels 宿主、也不在 virtio_gpu(控制台能上 4K),而在 Hyprland —— aquamarine 后端**只能在启动时**设 4K,运行时无法切上去。
- **解法(两处,缺一不可)**:
  1. 内核启动参数(systemd-boot `/boot/loader/entries/archlinux-core-main.conf`):
     `video=Virtual-1:3840x2160@60` —— 开机即分配 4K framebuffer。
  2. `config/hypr/conf/monitor.conf`:`monitor=,3840x2160,auto,1.5`
     —— scale 1.5 → 逻辑分辨率正好 2560x1440(整数倍,清晰),以 4K 渲染。
- **要改 4K 目标**:同时改内核 `video=` 参数和 monitor.conf,然后**重启**。运行时不要改分辨率。

### 2. 鼠标光标消失 → 软件光标
- virtio_gpu 的硬件光标平面不可靠,改分辨率后会丢。
- `config/hypr/conf/custom.conf`:`cursor { no_hardware_cursors = true }`。

### 3. 防止 GPU "wedge"(画面卡死)→ 传统 KMS
- 现象:运行时改模式偶发 "drm: Cannot commit when a page-flip is awaiting",scanout 卡死,只能重登录恢复(aquamarine issue #307)。
- 解法:`config/hypr/conf/environments/default.conf` 加
  `env = AQ_NO_ATOMIC,1` + `env = AQ_NO_MODIFIERS,1` —— 改用传统 KMS,超限模式优雅回退而非卡死。
  (注意是 `AQ_*` 变量,不是 `WLR_*`;需重登录一次生效。)

### 4. SUPER+H 最小化(暂存区/scratchpad)
- Hyprland 没有传统"最小化到 dock"。用特殊工作区等效:
  - `SUPER + H` → `movetoworkspacesilent special:magic`(藏起当前窗口,焦点不跟随)
  - `` SUPER + ` `` → `togglespecialworkspace magic`(呼出/收起暂存区)
- 配置在 `config/hypr/conf/keybindings/default.conf`。

### 5. 输入法(fcitx5)随 Hyprland 启动
- `config/hypr/conf/custom.conf`:`exec-once = fcitx5 -d` + `QT_IM_MODULE/XMODIFIERS/SDL_IM_MODULE` 环境变量。

### 关于符号链接
`~/.config/hypr/` 下这些文件本是指向 ML4W 基座的符号链接,被**就地编辑**过(改动落在 ML4W 副本里)。
仓库用 `cp -L` 取了解析后的真实内容,因此重装 ML4W 后,把这些文件覆盖回去即可恢复本机定制。
