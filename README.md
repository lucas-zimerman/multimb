# multimb

One dashboard for every agent started with [`mb`](https://github.com/lucas-zimerman/multibranch-cloner), across all your projects. `mb` itself needs no changes.

```
 multimb   ! 1 needs you   ✓ 1 finished   ● 1 working   ○ 0 idle

 ! needs you  58s  sentry-dart/lz/fix/foo      Tea or coffee question
 ✓ finished    2m  mt2d/lz/new-map             Add the new map
 ● working         sentry-java/lz/feat/bar     [other terminal] PR reviews

── sentry-dart/lz/fix/foo ─────────────────────────────────────────
 (live preview of the selected agent)
```

## Setup

Needs Linux or macOS, Python 3.8+, tmux and `mb`.

```bash
ln -s "$PWD/multimb" ~/.local/bin/multimb
multimb add ~/Dev     # registers every mb install found in there
multimb
```

Projects are shown by folder name. To use your own name, add a single project with one (this also renames a project you already added):

```bash
multimb add ~/Dev/sentry/sentry-dart "My dart app"
```

Project names use the `tab_color` from each project's `mb` settings. In Konsole, the tab also takes the project's color and the agent's name while you are inside an agent, and gets its own title and color back on `Ctrl-Q`.

Projects are stored in `~/.config/multimb/projects`, one per line: the path, the name and the ssh command, separated by tabs. The last two are optional.

## Projects on other machines

```bash
multimb remoteadd "ssh me@my-mac" "~/Dev/app" "Mac app"
```

They appear in the same list and every key works on them. The name is optional, and without one the folder may contain several projects. Quote the path, so that `~` means the home folder on the other machine.

- The other machine needs python3 and `mb`, but not multimb: it is sent over ssh each time.
- With tmux on the other machine, agents keep running there when the connection drops. They show as "offline" until multimb reconnects, which it keeps trying.
- Without tmux there, agents run over ssh in a tmux on this machine, marked "[stops if disconnected]". They survive quitting multimb and short network drops, but not this machine shutting down or losing the connection for long. `claude --continue` in the clone picks the conversation up again.
- ssh must log in without asking for a password (`ssh-copy-id me@my-mac`).

## Keys

| Key | Action |
| --- | --- |
| `Enter` | Open the selected agent. On a stopped clone: run `mb open` |
| `Ctrl-Q` | Inside an agent: back to the list, the agent keeps running |
| `n` | `mb clone`: pick a project, type a branch. Opens the clone if it already exists |
| `o` | `mb open`: pick a project, then one of its clones |
| `l` | `mb list`: pick a project, shows its clones with last access, branch and PR |
| `c` | `mb clear`: pick a project, removes the clones whose PR was merged. Warns about agents still running there, and always asks |
| `a` | Also list clones without an agent |
| `/` | Filter by project, branch, title or status (`Esc` clears) |
| `r` / `x` | Restart / stop the agent. The clone is never deleted |
| `q` | Quit the dashboard, agents keep running |

`multimb list` prints the running agents, for scripts.

## How it works

- Agents started here run in a private tmux server (`tmux -L multimb`).
- Claude's status comes from `claude agents --json`. For other agents it is a guess: no output for 4 seconds counts as finished.
- "finished" means the agent stopped working while the dashboard was open and you have not opened it since.
- The terminal bell rings when an agent finishes, also while you are inside another agent. To play a sound instead, put or link it at `~/.config/multimb/finished.mp3` (or another audio type; needs `paplay` or `afplay`). The sound skips Claude agents on this machine: use a Claude `Stop` hook for those.
- Claude sessions you started with plain `mb` in another terminal are listed too, with their latest messages. `Enter` switches to their tab in Konsole; elsewhere you can only read them. Other agents started that way are not detected.
