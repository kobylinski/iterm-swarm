---
name: iterm-swarm
description: >-
  Drive iTerm2 panes from the agent: map the window's tabs and panes with their sizes and free
  room; open a tab of up to eight tagged panes each running a command; split a pane into an
  existing tab; colour a tab; type into a pane, press keys, read its screen, wait for output,
  and close panes. Use when the user wants several
  CLI agents or processes started side by side in iTerm ("open these in tabs", "open a pane
  next to X", "start these agents in iTerm"), wants to send input to or read output from another
  iTerm pane, or asks what is running in their iTerm windows. macOS with iTerm2 only.
---

# iterm-swarm

`bin/iterm-swarm` (next to this file) is a facade over iTerm2. Run it with its full path from
this skill's base directory. It needs macOS, iTerm2 and `python3`; the first call makes macOS ask
once to let the terminal control iTerm. `map` also uses iTerm's Python API (on by default in
recent iTerm; Settings > General > Magic) and the `iterm2` package, which it fetches through
`uv` when it is not installed.

## Scope: the window you are in

Every command works in the iTerm window it runs from (iTerm's front window when run outside
iTerm): `map` and `list` show it, names resolve in it, `tab` opens there. Add `--all` to reach
every window. A pane id works anywhere. A name found only in another window is refused with a
hint to add `--all`, so you never act on a pane in someone else's window by accident.

## New panes start where you are

`tab` and `split` first type `cd <the directory iterm-swarm was run from>` in each new pane, and
run its CMD only if that `cd` worked (`cd … && CMD`). `--cwd DIR` starts it elsewhere; `--cwd ''`
leaves it where the shell starts (usually home).

## See the space first: `map`

```
w76141 · this window · 1200x1884 px, portrait · 2 tab(s)
t1 2/8 shown               t2 2/8
+----------------------+   +-----------+----------+
|1*                    |   |1 Ida      |2 probe   |
|                      |   |           |          |
+----------------------+   |           |          |
|2                     |   |           |          |
+----------------------+   +-----------+----------+

t1 1  826D564B  148x79   -          ◐ build watcher          you are here; most room, split below: 2 x 148x39
t1 2  023CCA29  148x27   -          ~/src (-zsh)
t1    6 more pane(s) fit
```

Each tab is drawn to scale: pane number, `*` for your own pane, its tag. Below: every pane's id,
columns x rows, tag and title; the pane with the most room and what splitting it would give; how
many more panes fit (eight per tab). `--json` gives the frames in pixels; `--width N` sizes the
drawing. Run `map` before placing panes, and again after, to check the result.

## Addressing panes

Every command takes a TARGET:

| TARGET | Means |
|---|---|
| a UUID | the pane's unique id, as `list` prints it |
| `self` | the pane this command runs in (`$ITERM_SESSION_ID`) |
| a name | the pane tagged with it (iTerm variable `user.swarm_tag`), else the one pane whose title contains it |

An ambiguous name is refused with the candidates; use the id then. Tag every pane you create, and
address your own panes by tag. Titles change as programs run; tags and ids do not.

## Commands

```sh
iterm-swarm map [--all] [--json] [--width N]                # tabs drawn to scale, sizes, free room
iterm-swarm list [--all] [--json]                           # window, tab, pane id, size, tty, tag, title
iterm-swarm tab [--window current|new|<id>] [--layout auto|wide|tall] [--color C] [--cwd DIR] --pane NAME=CMD [--pane NAME=CMD ...]
iterm-swarm split TARGET [--beside|--below|--above|--left] [--tag NAME] [--run CMD] [--cwd DIR]
iterm-swarm resize TARGET=WEIGHT ... [--axis rows|columns]   # e.g. top=1 mid=2 bottom=1 -> 1/4 1/2 1/4
iterm-swarm color TARGET red|orange|yellow|green|teal|blue|purple|pink|gray|#rrggbb|reset [--pane]
iterm-swarm tag TARGET NAME
iterm-swarm send TARGET TEXT [--no-enter]
iterm-swarm key TARGET enter|ctrl-c|ctrl-d|escape|tab
iterm-swarm read TARGET [--lines N]
iterm-swarm wait TARGET REGEX [--timeout S]                 # exit 2 on timeout
iterm-swarm focus TARGET
iterm-swarm close TARGET [TARGET ...]
```

Every command that takes a TARGET also takes `--all`.

- `tab` opens one tab with one to eight panes. `--window current` (default) is the window this
  command runs in; `new` opens a window. It prints each new pane's id and tag.
- `split` adds one pane next to TARGET, in TARGET's tab, and prints its id. It refuses when the
  tab already holds eight panes: open a new tab.
- `color` colours TARGET's tab: iTerm keeps the colour per pane and shows the active pane's, so
  every pane in the tab gets it (`--pane` for one). It writes iTerm's colour escape to the
  pane's terminal device, so nothing is typed into the pane. `tab --color` colours a new tab.

## Layout follows the shape of the space

Screens are often rotated, and a window on a portrait screen is taller than wide. Splitting it
side by side first gives slivers, so both commands look at the shape before the first split:

- `tab` reads the window's bounds. **Wide**: columns first (up to four), a second row under the
  first columns. **Tall**: rows first (up to four), a second column beside the first rows.
  `--layout wide|tall` overrides. The first-axis panes are split largest-first, so two and four
  come out equal (three cannot: iTerm halves a pane, giving 1/4, 1/4, 1/2).
- `split` reads the target pane's columns and rows (a cell is about twice as tall as wide) and
  cuts across its longer side: beside in a wide pane, below in a tall one. `--beside` and
  `--below` override.
- `send` types TEXT, waits a moment, then presses Enter as a separate keystroke. Agent TUIs
  (Claude Code, Codex) read fast typing as a paste and keep a newline inside it, so text and
  Enter must be two events. `--no-enter` only types.
- `read` prints the visible screen text; `wait` polls it until the regex matches (multi-line:
  `^` and `$` match at each line).

## Starting programs in panes

This tool knows no agent, team or project: the caller brings each pane's command. Start each
program with `tab` or `split`, giving its whole launch command (and an agent's first prompt) in
CMD:

```sh
cd ~/app
iterm-swarm tab --pane "server=npm run dev" \
                --pane "reviewer=claude 'Review the open diff.'"
iterm-swarm split reviewer --tag tests --run "npm test -- --watch"
```

A project that starts a fixed set of agents keeps that list, their commands and prompts in its
own script, and calls this tool for the panes.

- A launch line longer than 900 bytes is written to a script file and sourced in the pane, because
  a terminal line holds at most 1024 bytes and longer input is cut off silently, leaving the shell
  waiting for a closing quote.
- A CLI that stops at a startup confirmation (a trust or warning screen) waits for Enter:
  `wait <pane> '<text of the prompt>'` then `key <pane> enter`. Press it only after reading the
  screen shows that prompt. Run from inside the pane itself, in the background before the CLI
  starts: `((iterm-swarm wait self '<pattern>' && iterm-swarm key self enter) >/dev/null 2>&1 &); <cli>`.

## A pattern can match the command that was typed

The typed command line is on the screen too, and it wraps, so any word in it can also land at
the start of a line. A `wait` for text the command contains matches at once. Write the pattern
so the command cannot match it: a bracket (`developmen[t]` matches "development", but not its own
spelling), or output the command computes (`echo DONE-$((1+1))`, then wait for `^DONE-2$`).

## Rules

- **Look before you act.** `list` first; act only on panes you created or the user named.
- **Typing into someone's pane is acting as them.** Text sent to an agent's pane becomes its next
  prompt and starts a turn. Do it only when the user asks for that pane.
- **Close by id or tag, never by position.** Tab and window indexes shift as tabs close; a loop
  over positions closes the wrong panes.
- **Do not test AppleScript with `osascript -e`.** It runs the script. Compile-check with
  `osacompile -o /dev/null file.applescript`.
