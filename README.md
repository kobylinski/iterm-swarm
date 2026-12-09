# iterm-swarm

An agent skill and a small command that let a coding agent drive **iTerm2**: open tabs of panes,
start a CLI agent in each, type into a pane, read what it shows, and close it again. Built to wake
several CLI agents or processes side by side with one command, and to keep talking to them
afterwards. It knows nothing about any agent: you bring the commands, it runs the panes.

```sh
cd ~/app
iterm-swarm tab --pane "server=npm run dev" \
                --pane "reviewer=claude 'Review the open diff.'"
iterm-swarm wait server 'ready' --timeout 60
iterm-swarm send reviewer "Summarise your findings in three lines."
iterm-swarm read reviewer --lines 5
iterm-swarm close server reviewer
```

macOS with iTerm2 and `python3` only. The command is one Python file over `osascript`; `map`
also reads iTerm's Python API through the `iterm2` package, fetched by `uv` if it is missing.

## What it does

| Command | |
|---|---|
| `map [--all] [--json]` | the window's tabs drawn to scale: panes, sizes, which has room, how many more fit |
| `list [--all] [--json]` | windows, tabs and panes as rows: id, size, tty, tag, title |
| `tab [--layout auto\|wide\|tall] [--color C] --pane NAME=CMD ...` | one tab of 1–8 tagged panes, each running CMD |
| `split TARGET [--beside\|--below\|--above\|--left] [--tag N] [--run CMD]` | a new pane next to TARGET, in its tab |
| `resize TARGET=WEIGHT ...` | share those panes' space by weight: `a=1 b=2 c=1` gives ¼ ½ ¼ |
| `tag TARGET NAME` | tag a pane (iTerm variable `user.swarm_tag`) |
| `send TARGET TEXT [--no-enter]` | type, then press Enter as its own keystroke |
| `key TARGET enter\|ctrl-c\|ctrl-d\|escape\|tab` | press one key |
| `read TARGET [--lines N]` | the pane's screen text |
| `wait TARGET REGEX [--timeout S]` | until the screen matches |
| `focus TARGET` | bring the pane forward |
| `color TARGET COLOR\|reset [--pane]` | colour TARGET's tab |
| `close TARGET ...` | close panes |

A TARGET is a pane id, `self`, or a tag (falling back to a unique title match). Everything works
in the window the command runs from; `--all` reaches every window. A tab holds at most eight
panes. New panes start in the directory the command was run from (`--cwd DIR` for another).

## Things it handles for you

- **Agent TUIs swallow Enter.** Claude Code and Codex read fast typing as a paste, and a trailing
  newline stays inside it. `send` types the text, pauses, then presses Enter separately.
- **The 1024-byte line.** A terminal in canonical mode drops input past 1024 bytes on one line,
  leaving the shell waiting for a closing quote. Launch commands longer than 900 bytes are
  written to a script file and sourced in the pane.
- **Rotated screens.** A window on a portrait screen is taller than wide. `tab` stacks rows first
  there and columns first in a wide window; `split` cuts a pane across its longer side.
- **Shifting indexes.** Tabs and windows renumber as they close, so everything is addressed by
  pane id or tag, never by position.

## Install

**`npx skills` (any agent)**:

```
npx skills add kobylinski/iterm-swarm
```

**Claude Code plugin**. The repository is its own marketplace:

```
/plugin marketplace add kobylinski/iterm-swarm
/plugin install iterm-swarm@iterm-swarm
```

**Manual**: copy the skill folder (it carries the command in `bin/`):

```
cp -r skills/iterm-swarm ~/.claude/skills/
```

To use the command from a shell as well, link it onto your `PATH`:

```
ln -s ~/.claude/skills/iterm-swarm/bin/iterm-swarm /usr/local/bin/iterm-swarm
```

The first call asks macOS to let your terminal control iTerm (System Settings → Privacy &
Security → Automation).

## License

MIT
