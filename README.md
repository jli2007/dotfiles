![terminal](terminal.png)

## dotfiles

terminal and agent config for macos. real files live here, `~/.config/*` symlinks point back at them.

setup on a new machine:

```sh
git clone https://github.com/jli2007/dotfiles.git ~/dotfiles && ~/dotfiles/install.sh
```

see `changelog.txt` for every setting that differs from a default.

### layers

- `.config/ghostty/config` — window, font, colors. ghostty only
- `.config/tmux/tmux.conf` — panes, windows, sessions. only inside tmux
- `zsh/dotfiles.zsh` — prompt, aliases, history. every terminal
- `AGENTS.md` — agent rules. imported by claude, symlinked into codex

### tmux

prefix is `ctrl+space` (or `cmd+space` in ghostty).

- `tmux` new session, `tmux a` attach, `tmux ls` list
- `prefix d` detach, session keeps running
- `prefix | -` split right / down, in the current directory
- `prefix h j k l` move between panes
- `prefix H J K L` resize, repeatable
- `prefix c n p` new window, next, prev
- `prefix 1-9` jump to window
- `prefix z` zoom pane fullscreen
- `prefix x` close pane
- `prefix [` scroll mode — `v` select, `y` copy, `q` quit
- `prefix r` reload config

### nvim

**basics**

- `i` start typing, `esc` stop typing
- `ctrl+z` undo, `ctrl+y` redo
- `o` new line below, `dd` delete line
- `ctrl+a` then `y` copy the whole file
- `:w` save, `:wq` save and quit, `:q!` quit without saving

**shortcuts** (press `esc` first, or press `space` and wait to see them all)

- `space f` open a file by name
- `space s` search text in all files
- `space /` search in this file
- `space b` switch between open files
- `space e` browse folders
- `space g` git
- `space w` save
- `ctrl+h j k l` move between splits

first launch downloads plugins, needs internet once.

### shell

- `copy` copy the last command and its output
- `copyall` copy everything in the pane
- `ff` system info
- `ctrl+r` search past commands
- `ctrl+t` search for a file
- `alt+c` search for a folder and cd into it
- `ctrl+f` accept the grey suggestion

### reverting

- one file: `git restore <file>` drops uncommitted changes, `git log -p <file>` shows old versions
- shell: delete the `>>> dotfiles >>>` block in `~/.zshrc`
- one tool: `rm ~/.config/<tool>`, it falls back to stock defaults
- backups: `~/.zshrc.backup-*`, `~/.claude/settings.json.backup-*`
