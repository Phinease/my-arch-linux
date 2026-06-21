# Zsh 自定义配置指南

> 环境：Arch Linux (ARM) + Hyprland + ML4W + Kitty + Zsh

## 问题与解决方案

### 问题 1 & 2：粘贴命令的异常行为

**现象：**
- 粘贴多行命令时，所有命令挤在一起执行，而不是逐行反馈结果
- 粘贴单行命令时，末尾会多出一个空行，且无法删除

**原因：**
Zsh 的 `bracketed paste` 模式会将粘贴内容作为整体处理，保留了末尾的换行符。

**解决方案：**
自定义粘贴处理函数，去除末尾换行但保留正常内容：

```zsh
# 自定义粘贴处理：去除末尾换行但保留内容
bracketed-paste-magic() {
    zle .bracketed-paste
    # 只去除末尾的换行符，不动其他内容
    LBUFFER="${LBUFFER%$'\n'}"
}
zle -N bracketed-paste bracketed-paste-magic
```

> **注意：** 不要使用 `unset zle_bracketed_paste`，这会导致粘贴时丢失空格。

---

### 问题 3：命令输出高亮 error/warning 等关键词

**现象：**
命令输出中的 error、warning 等关键词没有颜色区分，难以快速定位问题。

**解决方案：**

#### 方案 A：安装 grc（推荐用于常见命令）

```bash
sudo pacman -S grc
```

grc 为常见命令（gcc、make、ping 等）提供了预置的高亮配置。

#### 方案 B：自定义高亮函数（通用）

```zsh
# 高亮关键词的 sed 表达式
__hl_sed_args=(
    -e 's/\b\([Ee]rror\|ERROR\|FATAL\|fatal\|FAIL\|fail\|Failed\|failed\)\b/\x1b[1;31m&\x1b[0m/g'
    -e 's/\b\([Ww]arning\|WARNING\|WARN\|warn\)\b/\x1b[1;33m&\x1b[0m/g'
    -e 's/\b\([Ss]uccess\|SUCCESS\|OK\|ok\|PASS\|pass\|Passed\|passed\)\b/\x1b[1;32m&\x1b[0m/g'
    -e 's/\b\([Ii]nfo\|INFO\|NOTE\|note\|Notice\|notice\)\b/\x1b[1;36m&\x1b[0m/g'
    -e 's/\b\([Dd]ebug\|DEBUG\)\b/\x1b[1;35m&\x1b[0m/g'
)

# 手动高亮函数
highlight_output() {
    "$@" 2>&1 | sed "${__hl_sed_args[@]}"
}
alias hl='highlight_output'
```

**高亮颜色说明：**
| 颜色 | 关键词 |
|------|--------|
| 红色 | error, ERROR, fatal, FATAL, fail, FAIL, failed, Failed |
| 黄色 | warning, WARNING, warn, WARN |
| 绿色 | success, SUCCESS, ok, OK, pass, PASS, passed, Passed |
| 青色 | info, INFO, note, NOTE, notice, Notice |
| 紫色 | debug, DEBUG |

**使用方式：**

1. **为常用命令设置别名（自动高亮）：**
```zsh
alias latexmk='hl latexmk'
alias make='hl make'
alias cargo='hl cargo'
alias npm='hl npm'
# ... 添加更多需要的命令
```

2. **手动高亮任意命令：**
```bash
hl some_command args
```

3. **快捷键重放上一条命令并高亮（Ctrl+H）：**
```zsh
hl-last-command() {
    local last_cmd=$(fc -ln -1)
    echo ">>> 高亮重放: $last_cmd"
    eval "$last_cmd" 2>&1 | sed "${__hl_sed_args[@]}"
}
zle -N hl-last-command
bindkey '^H' hl-last-command
```

---

### 问题 4：基于输入前缀的历史搜索

**需求：**
输入部分命令后按上键，搜索以该前缀开头的历史记录，并高亮显示匹配部分。

**解决方案：使用 zsh-history-substring-search 插件**

#### 安装

```bash
git clone https://github.com/zsh-users/zsh-history-substring-search.git \
    ~/.zsh/plugins/zsh-history-substring-search
```

#### 配置

```zsh
# 加载插件
source ~/.zsh/plugins/zsh-history-substring-search/zsh-history-substring-search.zsh

# 高亮颜色配置
HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_FOUND='bg=green,fg=white,bold'      # 匹配到时
HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_NOT_FOUND='bg=red,fg=white,bold'    # 未匹配时

# 绑定上下键
bindkey "^[[A" history-substring-search-up    # 上键
bindkey "^[[B" history-substring-search-down  # 下键
bindkey "^[OA" history-substring-search-up    # 上键（兼容某些终端）
bindkey "^[OB" history-substring-search-down  # 下键（兼容某些终端）
```

**使用效果：**
- 输入 `git` 按上键 → 搜索包含 `git` 的历史命令
- 匹配的子串会高亮显示（绿底白字）
- 没有匹配时显示红底白字

---

## ML4W 配置文件加载顺序

ML4W 的 `.zshrc` 加载顺序：

1. Kitty shell integration
2. `~/.config/zshrc/*` 模块化配置
3. 插件（fzf-tab, zsh-autosuggestions, zsh-syntax-highlighting）
4. Starship prompt
5. `bindkey -e`（emacs 模式）
6. 其他配置
7. **`~/.zshrc_custom`（必须放在最后！）**

### 重要提示

自定义配置文件 `~/.zshrc_custom` **必须在 `.zshrc` 最末尾加载**，否则按键绑定会被后续的 `bindkey -e` 覆盖。

在 `~/.zshrc` 末尾添加：

```zsh
# 加载自定义配置（必须放在最后）
[[ -f ~/.zshrc_custom ]] && source ~/.zshrc_custom
```

---

## 完整的 ~/.zshrc_custom 配置

```zsh
# -----------------------------------------------------
# 自定义 ZSH 配置
# -----------------------------------------------------

# =====================================================
# 修复粘贴行为
# =====================================================
bracketed-paste-magic() {
    zle .bracketed-paste
    LBUFFER="${LBUFFER%$'\n'}"
}
zle -N bracketed-paste bracketed-paste-magic

# =====================================================
# 输出高亮
# =====================================================
__hl_sed_args=(
    -e 's/\b\([Ee]rror\|ERROR\|FATAL\|fatal\|FAIL\|fail\|Failed\|failed\)\b/\x1b[1;31m&\x1b[0m/g'
    -e 's/\b\([Ww]arning\|WARNING\|WARN\|warn\)\b/\x1b[1;33m&\x1b[0m/g'
    -e 's/\b\([Ss]uccess\|SUCCESS\|OK\|ok\|PASS\|pass\|Passed\|passed\)\b/\x1b[1;32m&\x1b[0m/g'
    -e 's/\b\([Ii]nfo\|INFO\|NOTE\|note\|Notice\|notice\)\b/\x1b[1;36m&\x1b[0m/g'
    -e 's/\b\([Dd]ebug\|DEBUG\)\b/\x1b[1;35m&\x1b[0m/g'
)

highlight_output() {
    "$@" 2>&1 | sed "${__hl_sed_args[@]}"
}
alias hl='highlight_output'

# 常用命令高亮别名
alias latexmk='hl latexmk'
alias make='hl make'
alias cmake='hl cmake'
alias cargo='hl cargo'
alias npm='hl npm'
alias gcc='hl gcc'
alias g++='hl g++'

# Ctrl+H 重放上一条命令并高亮
hl-last-command() {
    local last_cmd=$(fc -ln -1)
    echo ">>> 高亮重放: $last_cmd"
    eval "$last_cmd" 2>&1 | sed "${__hl_sed_args[@]}"
}
zle -N hl-last-command
bindkey '^H' hl-last-command

# =====================================================
# 历史记录优化
# =====================================================
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_ALL_DUPS
setopt HIST_FIND_NO_DUPS
setopt SHARE_HISTORY

# =====================================================
# 历史子串搜索插件
# =====================================================
source ~/.zsh/plugins/zsh-history-substring-search/zsh-history-substring-search.zsh

HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_FOUND='bg=green,fg=white,bold'
HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_NOT_FOUND='bg=red,fg=white,bold'

bindkey "^[[A" history-substring-search-up
bindkey "^[[B" history-substring-search-down
bindkey "^[OA" history-substring-search-up
bindkey "^[OB" history-substring-search-down
```

---

## 快速参考

| 功能 | 操作 |
|------|------|
| 高亮任意命令输出 | `hl command args` |
| 重放上一条命令并高亮 | `Ctrl+H` |
| 基于前缀搜索历史 | 输入部分命令 + `上/下键` |
| 接受自动建议 | `Ctrl+E` 或 `→` |

---

## 相关插件列表

| 插件 | 功能 | 仓库 |
|------|------|------|
| zsh-history-substring-search | 历史子串搜索 | https://github.com/zsh-users/zsh-history-substring-search |
| zsh-autosuggestions | 命令自动建议 | https://github.com/zsh-users/zsh-autosuggestions |
| zsh-syntax-highlighting | 命令语法高亮 | https://github.com/zsh-users/zsh-syntax-highlighting |
| fzf-tab | 模糊补全 | https://github.com/Aloxaf/fzf-tab |
| grc | 命令输出着色 | https://github.com/garabik/grc |

---

## 当前实际配置快照(`~/.zshrc_custom`)

> 本节反映仓库 `config/zsh/.zshrc_custom` 的实际内容,是上面指南落地后的现状。
> `~/.zshrc` 是 ML4W 符号链接(勿改),末尾会 `source ~/.zshrc_custom` —— 所有个人定制都放这里,不会被 dotfiles 更新覆盖。

### 包含的自定义块
| 模块 | 作用 |
|------|------|
| **粘贴修复** | `bracketed-paste-magic` 去除粘贴末尾换行,保留空格 |
| **输出高亮** | 全局/按命令高亮 error/warning/success/info/debug 关键词;`hl` 函数、`Ctrl+H` 重放上条命令并高亮 |
| **构建命令别名** | latexmk/make/cmake/cargo/npm/pip/pytest 等自动套 `hl` 高亮 |
| **历史优化** | `HIST_IGNORE_DUPS`、`HIST_IGNORE_ALL_DUPS`、`HIST_FIND_NO_DUPS`、`SHARE_HISTORY` |
| **历史子串搜索** | 插件 zsh-history-substring-search;上/下方向键按已输入前缀搜历史 |
| **nnn 配置** | `NNN_PLUG='p:preview-tui'`、`NNN_FIFO=/tmp/nnn.fifo`、`NNN_SPLITSIZE=70`、`alias nnn='nnn -a -Pp'` |
| **PATH** | 追加 `$HOME/go/bin`、`$HOME/.opencode/bin` |
| **代理(默认开启)** | `http_proxy/https_proxy=http://127.0.0.1:7897`、`all_proxy=socks5://127.0.0.1:7897`(含大写版 + `no_proxy`);开关别名 `proxy-on`/`proxy-off`/`proxy-status` |

### zsh 插件(`~/.zsh/plugins/`,4 个,非本仓库备份)
| 插件 | 作用 |
|------|------|
| `fzf-tab` | 模糊补全菜单 + 预览 |
| `zsh-autosuggestions` | 灰字历史建议 |
| `zsh-history-substring-search` | 方向键子串搜历史 |
| `zsh-syntax-highlighting` | 实时语法高亮 |

> 这些插件是独立 clone 的,重装时 `git clone` 即可,故未纳入仓库(只在此记录)。

### 代理说明(public 仓库安全)
代理指向**本地回环** `127.0.0.1:7897`(clash-verge 的本地端口),非敏感信息。
真正的订阅链接/密钥在 clash-verge 自己的配置里,**未纳入本仓库**。
