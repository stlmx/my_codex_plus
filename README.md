# my_codex_plus

`my_codex_plus` 是一组给 Codex CLI 配套使用的小工具。目前仓库里主要包含
`codex-sessions`，也就是我们常说的 `codex-s`：一个用于搜索、查看和恢复本地
Codex 会话的命令行工具。

它适合这些场景：

- 忘了某次 Codex 对话在哪个目录里进行过，想按项目目录找回来。
- 只记得一个关键词，想在历史 prompt / assistant 回复里搜索。
- 想快速查看某个 session 的可读 transcript。
- 想在原来的工作目录里执行 `codex resume <session_id>` 继续之前的上下文。

## 工具列表

| 命令 | 说明 |
| --- | --- |
| `codex-sessions` | 主程序，支持 TUI、列表、搜索、查看 transcript、恢复会话 |
| `codex-s` | `codex-sessions` 的短命令 wrapper，用法完全一致 |

## 工作原理

工具会读取本机 Codex CLI 保存的会话文件：

- `~/.codex/sessions`
- `~/.codex/archived_sessions`
- `~/.codex/session_index.jsonl`
- `~/.codex/history.jsonl`

然后解析出：

- session id
- 标题
- 创建/更新时间
- 当前工作目录 `cwd`
- 历史工作目录
- 可读的用户消息和助手回复片段
- 原始 JSONL 文件路径

搜索时会匹配标题、目录、session id、路径和可读对话内容。

## 环境要求

- Python 3.9 或更新版本
- 终端支持 `curses`
- 如果要使用恢复功能，需要 `codex` 命令已经在 `PATH` 里

macOS 通常自带可用的 `curses`。Debian/Ubuntu 如果缺少 curses，可以安装：

```sh
sudo apt update
sudo apt install python3-curses
```

## 安装

克隆仓库：

```sh
git clone https://github.com/stlmx/my_codex_plus.git
cd my_codex_plus
```

安装到当前用户的 `~/.local/bin`：

```sh
mkdir -p ~/.local/bin
cp bin/codex-sessions bin/codex-s ~/.local/bin/
chmod +x ~/.local/bin/codex-sessions ~/.local/bin/codex-s
```

确认 `~/.local/bin` 在 `PATH` 中：

```sh
echo "$PATH"
```

如果没有，可以把下面这行加入 `~/.zshrc`、`~/.bashrc` 或对应 shell 配置：

```sh
export PATH="$HOME/.local/bin:$PATH"
```

重新打开终端，或执行：

```sh
source ~/.zshrc
```

验证安装：

```sh
codex-s --list -n 5
```

## 基本用法

### 打开交互式界面

```sh
codex-s
```

不带参数时，如果当前终端是 TTY，会打开交互式 TUI。

### 列出最近会话

```sh
codex-s --list -n 20
```

### 按关键词搜索

```sh
codex-s zta2 --list
codex-s "third party platform" --list
```

多个关键词会同时匹配，结果按更新时间倒序排列。

### 按工作目录过滤

```sh
codex-s --cwd sensetime --list
codex-s --cwd "深圳大模型" --list
```

### 显示 JSONL 文件路径

```sh
codex-s zta2 --list --path
```

### 输出 JSONL 格式

```sh
codex-s zta2 --json
```

适合接到其他脚本里处理。

### 查看某个 session 的可读 transcript

```sh
codex-s --show <session_id>
```

默认会截断较长消息。如果想完整输出：

```sh
codex-s --show <session_id> --full
```

### 限制输出数量

```sh
codex-s --list -n 50
```

### 输出全部匹配结果

```sh
codex-s zta2 --list --all
```

## TUI 快捷键

打开 TUI：

```sh
codex-s
```

界面左侧是 `work_dirs`，右侧是该目录下的会话列表和预览。

| 快捷键 | 作用 |
| --- | --- |
| `↑` / `↓` 或 `j` / `k` | 移动当前列表选中项 |
| `Tab` | 在左侧目录列表和右侧会话列表之间切换焦点 |
| `Enter` / `→` | 打开当前目录，右侧显示该目录下的会话 |
| `b` | 从右侧返回左侧，并清空关键词搜索 |
| `/` | 开始全局关键词搜索 |
| `Esc` | 依次清空关键词、目录筛选，并把焦点切回左侧 |
| `[` / `]` | 缩小或放大左侧目录栏 |
| `m` | 开关鼠标调宽模式 |
| `r` | 对选中会话执行 `codex resume <session_id>` |
| `?` | 打开帮助页 |
| `q` | 退出 |

## 恢复会话

在 TUI 中选中某个 session 后按 `r`，工具会执行：

```sh
codex resume <session_id>
```

如果该 session 记录的原始工作目录仍然存在，工具会先切换到那个目录，再执行
`codex resume`。这可以避免恢复上下文后不在正确项目目录的问题。

也可以先通过列表找到 session id：

```sh
codex-s zta2 --list
```

然后手动恢复：

```sh
codex resume <session_id>
```

## 在 Linux 服务器上使用

这个工具是 Python 脚本，不依赖 macOS 专有能力，所以 Linux 服务器也可以使用。

把仓库克隆到服务器：

```sh
git clone https://github.com/stlmx/my_codex_plus.git
cd my_codex_plus
mkdir -p ~/.local/bin
cp bin/codex-sessions bin/codex-s ~/.local/bin/
chmod +x ~/.local/bin/codex-sessions ~/.local/bin/codex-s
```

检查依赖：

```sh
python3 --version
python3 -c 'import curses, json, pathlib'
which codex
```

如果只是搜索和查看历史，不一定需要 `codex` 命令；但如果要按 `r` 恢复会话，就必须安装
Codex CLI 并确保 `codex` 在 `PATH` 里。

注意：工具只读取当前机器上的 `~/.codex` 目录。服务器上运行时，它看到的是服务器自己的
Codex 会话历史，不会自动读取你 Mac 上的历史。

## 常见问题

### 运行后没有任何会话

检查当前用户下是否存在 Codex 会话文件：

```sh
ls ~/.codex/sessions ~/.codex/archived_sessions
```

如果你是在新机器上第一次使用 Codex，可能还没有历史会话。

### `No module named _curses`

Debian/Ubuntu 安装：

```sh
sudo apt install python3-curses
```

### TUI 显示错乱

尝试放大终端窗口。TUI 至少需要约 `70x12` 的终端尺寸。

如果中文宽度显示异常，确认终端 locale 是 UTF-8：

```sh
locale
```

### 按 `r` 后提示找不到 `codex`

说明 `codex` 不在当前 shell 的 `PATH` 中。先检查：

```sh
which codex
```

如果 `codex` 安装在其他位置，需要把对应目录加入 `PATH`。

### 搜索结果太少

可以先只用一个关键词：

```sh
codex-s zta2 --list
```

如果关键词包含空格，请加引号：

```sh
codex-s "model report" --list
```

## 开发说明

仓库结构：

```text
.
├── README.md
└── bin
    ├── codex-s
    └── codex-sessions
```

本地语法检查：

```sh
python3 -m py_compile bin/codex-sessions
```

快速运行：

```sh
./bin/codex-s --list -n 5
```

`bin/codex-s` 只是短命令 wrapper，主逻辑都在 `bin/codex-sessions` 中。

## License

目前未声明开源许可证。如果需要公开给其他人长期使用，建议后续补充一个明确的 LICENSE 文件。
