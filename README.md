# tmux-config

My tmux configuration.

`config` · [bok1c4.com](https://bok1c4.com)

```tmux
set -g escape-time 0 
set-option -s escape-time 0
set-option -sg escape-time 0

set -g default-terminal "xterm-256color"

set -g mouse on
set -g status-interval 0

# Reload configuration
unbind r
bind r source-file ~/.tmux.conf

# Act like Vim
setw -g mode-keys vi
bind-key h select-pane -L
bind-key j select-pane -D
bind-key k select-pane -U
bind-key l select-pane -R

# Reload tmux environment variables when reloading the config
bind r source-file ~/.tmux.conf \; display-message "Tmux config reloaded!"
```
