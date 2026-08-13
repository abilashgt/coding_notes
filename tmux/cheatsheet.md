# tmux Cheatsheet

## Prefix Key

- Default prefix: `Ctrl-b`
- Below, `Prefix` means `Ctrl-b`, then the next key

## Sessions

- Start new session: `tmux`
- Start named session: `tmux new -s work`
- List sessions: `tmux ls`
- Attach to session: `tmux attach -t work`
- Detach from session: `Prefix d`
- Kill session: `tmux kill-session -t work`
- Rename current session: `Prefix $`
- Switch to next session: `Prefix )`
- Switch to previous session: `Prefix (`

## Windows

- New window: `Prefix c`
- Rename window: `Prefix ,`
- List windows: `Prefix w`
- Next window: `Prefix n`
- Previous window: `Prefix p`
- Go to window number: `Prefix 0` through `Prefix 9`
- Close current window: `exit` or `Prefix &`
- Find window: `Prefix f`

## Panes

- Split pane vertically: `Prefix %`
- Split pane horizontally: `Prefix "`
- Move to next pane: `Prefix o`
- Switch pane with arrows: `Prefix Left/Right/Up/Down`
- Show pane numbers: `Prefix q`
- Toggle pane zoom: `Prefix z`
- Swap panes: `Prefix {` or `Prefix }`
- Kill current pane: `Prefix x`
- Break pane into new window: `Prefix !`
- Join pane from another window: `Prefix :join-pane -s 1.2`

## Resizing Panes

- Resize left: `Prefix Ctrl-Left`
- Resize right: `Prefix Ctrl-Right`
- Resize up: `Prefix Ctrl-Up`
- Resize down: `Prefix Ctrl-Down`
- Resize by amount: `Prefix :resize-pane -L 5`

## Layouts

- Even horizontal: `Prefix Alt-1`
- Even vertical: `Prefix Alt-2`
- Main horizontal: `Prefix Alt-3`
- Main vertical: `Prefix Alt-4`
- Tiled: `Prefix Alt-5`
- Cycle layouts: `Prefix Space`

## Copy Mode and Scrolling

- Enter copy mode: `Prefix [`
- Scroll in copy mode: arrow keys, `PageUp`, `PageDown`
- Start selection in copy mode: `Space`
- Copy selection: `Enter`
- Paste buffer: `Prefix ]`
- Search forward: `/`
- Search backward: `?`
- Exit copy mode: `q`

## Command Mode

- Open command prompt: `Prefix :`
- Reload config: `tmux source-file ~/.tmux.conf`
- Show key bindings: `tmux list-keys`
- Show config options: `tmux show-options -g`

## Useful CLI Commands

- Send command to a pane: `tmux send-keys -t 0 'npm test' Enter`
- Capture pane output: `tmux capture-pane -p`
- Create detached session: `tmux new -d -s job`
- Run command in new session: `tmux new -s logs 'tail -f app.log'`

## Common Customizations

- Change prefix to `Ctrl-a`:

```tmux
unbind C-b
set -g prefix C-a
bind C-a send-prefix
```

- Enable mouse support:

```tmux
set -g mouse on
```

- Start windows and panes at index 1:

```tmux
set -g base-index 1
setw -g pane-base-index 1
```

## Notes

- `tmux` keeps terminal sessions running after you disconnect.
- Sessions contain windows, and windows contain panes.
- Use `Prefix ?` inside tmux to see current key bindings.
