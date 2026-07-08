# tmux-config

My tmux configuration.

## Layout

- `tmux.conf` — main config (lives at `~/.tmux.conf`)
- `which-key/config.yaml` — [tmux-which-key](https://github.com/alexwforsythe/tmux-which-key) menu
  (lives at `~/.tmux/plugins/tmux-which-key/config.yaml`; hand-kept mirror of the
  split/reload bindings in `tmux.conf` — update both together)

## Setup on a new machine

```sh
# config
ln -s "$PWD/tmux.conf" ~/.tmux.conf

# TPM (plugin manager) — then prefix + I inside tmux to install plugins
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# catppuccin theme (loaded directly, not via TPM)
mkdir -p ~/.config/tmux/plugins
git clone https://github.com/catppuccin/tmux.git ~/.config/tmux/plugins/catppuccin/tmux

# which-key menu config (after prefix + I has cloned the plugin)
cp which-key/config.yaml ~/.tmux/plugins/tmux-which-key/config.yaml
```
