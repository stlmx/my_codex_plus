# my_codex_plus

Small helper tools for working with local Codex CLI sessions.

## Included tools

- `codex-sessions`: search, inspect, and resume local Codex CLI sessions.
- `codex-s`: short wrapper for `codex-sessions`.

The tool scans:

- `~/.codex/sessions`
- `~/.codex/archived_sessions`

It can search by title, working directory, session id, JSONL path, and readable
prompt/assistant transcript text.

## Install

```sh
git clone https://github.com/stlmx/my_codex_plus.git
cd my_codex_plus
mkdir -p ~/.local/bin
cp bin/codex-sessions bin/codex-s ~/.local/bin/
chmod +x ~/.local/bin/codex-sessions ~/.local/bin/codex-s
```

Make sure `~/.local/bin` is in your `PATH`.

## Requirements

- Python 3
- A terminal with curses support
- `codex` in `PATH` if you want to use resume actions

On Debian/Ubuntu, install curses support if needed:

```sh
sudo apt install python3-curses
```

## Usage

Open the interactive TUI:

```sh
codex-s
```

List recent sessions:

```sh
codex-s --list -n 20
```

Search by keyword:

```sh
codex-s zta2 --list
```

Filter by working directory:

```sh
codex-s --cwd sensetime --list
```

Print one readable transcript:

```sh
codex-s --show <session_id>
```

Inside the TUI, press `?` for help. Press `r` on a selected session to run:

```sh
codex resume <session_id>
```

The resume command changes into the original session working directory when it
still exists.
