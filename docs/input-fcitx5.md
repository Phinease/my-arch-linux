# 输入法:fcitx5(双拼 / 自然码)

> 配置已备份在仓库 `config/fcitx5/`(`conf/` + `profile`)。这是用户独立创建的真实目录(非 ML4W 符号链接)。

## 概览

- **框架**:fcitx5
- **输入法**:拼音(`pinyin`),采用**双拼**方案 —— **自然码(Ziranma)**
- **默认输入组**:`Default`,布局 `us`,默认 IM `pinyin`(见 `config/fcitx5/profile`)

## 与 Hyprland 集成

fcitx5 由 Hyprland 启动并通过环境变量挂接(见 `config/hypr/conf/custom.conf`):

```
exec-once = fcitx5 -d
env = QT_IM_MODULE,fcitx
env = XMODIFIERS,@im=fcitx
env = SDL_IM_MODULE,fcitx
```

> 这保证 Qt / X11(XWayland)/ SDL 应用都能用上 fcitx5。
> GTK 应用一般通过 `GTK_IM_MODULE` 或 Wayland text-input 协议,ML4W 环境通常已处理。

## 关键设置(`config/fcitx5/conf/pinyin.conf`)

| 项 | 值 | 说明 |
|----|-----|------|
| `ShuangpinProfile` | **Ziranma** | 双拼方案 = 自然码 |
| `PageSize` | 7 | 每页候选数 |
| `SpellEnabled` | True | 显示英文候选 |
| `ChaiziEnabled` | True | 拆字候选 |
| `StrokeCandidateEnabled` | True | 笔画候选(h一/s丨/p丿/n㇏/z𠃍) |
| `ExtBEnabled` | True | 支持 CJK 扩展 B 区生僻字 |
| `CloudPinyinEnabled` | **False** | 云拼音关闭(隐私/离线) |
| `Prediction` | False | 预测输入关闭 |
| `QuickPhraseKey` | semicolon | `;` 触发快速短语 |
| `VAsQuickphrase` | True | `V` 触发快速短语 |

### 翻页 / 选词键
- 翻页:`-`/`=`,或方向键 `Up`/`Down`,或 `PageUp`/`PageDown`
- 选词:`空格`(首选)、`Tab`/`Shift+Tab` 切候选
- `[` / `]`:从词组中选字
- `` ` ``(grave):按笔画过滤

## 恢复

重装系统后,把 `config/fcitx5/` 复制回 `~/.config/fcitx5/`,确保已安装包:
`fcitx5 fcitx5-chinese-addons fcitx5-configtool`(以及 Hyprland 里的环境变量),重登录即可。
