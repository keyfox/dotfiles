# dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## What's included

| Target | Notes |
|---|---|
| `~/.config/fish/config.fish` | fish config. `cat` / `ls` aliases are set only when `batcat` / `lsd` are installed. Volta and opencode are added to `PATH` only where installed. |
| `~/.config/fish/conf.d/host-bg.fish` | Changes the terminal background color per host (OSC 11), re-sent at every prompt. Add a host and its color in this file. |
| `~/.config/fish/fish_plugins` | fish plugin list for [fisher](https://github.com/jorgebucaran/fisher). Plugin files themselves are not tracked here. |
| `~/.config/nvim/init.vim` | Neovim config |
| `~/.tmux.conf` | tmux config |

## Setup on a new machine

1. Install fish and chezmoi.
2. Apply the dotfiles:

   ```fish
   chezmoi init --apply keyfox
   ```

   The fisher update script and the tide settings script are skipped at this point because fisher and tide are not installed yet.
3. Install fisher and the plugins listed in `fish_plugins`:

   ```fish
   curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher update
   ```

4. Apply again to set the tide settings (see "tide settings" below):

   ```fish
   chezmoi apply
   ```

5. Open a new shell.

## Updating

```fish
chezmoi update
```

When `fish_plugins` has changed, `fisher update` runs automatically after apply (`run_onchange_after_fisher-update.fish.tmpl`). It is skipped if fisher is not installed, and apply fails if `fisher update` fails (for example, when offline).

## fish plugins

- Add or remove plugins with `fisher install` / `fisher remove`, then copy the updated `~/.config/fish/fish_plugins` into the source with `chezmoi add ~/.config/fish/fish_plugins`.
- Do not `chezmoi add` files installed by fisher (`functions/`, `completions/`, `conf.d/_tide_init.fish`, etc.).
- tide settings are stored in `fish_variables`, which is not applied by chezmoi (see `.chezmoiignore`). They are set by a script instead (see below).

## tide settings

`run_once_after_tide-settings.fish.tmpl` sets tide's universal variables (`tide_*`) to the values in `.chezmoitemplates/tide-settings.fish`.

- The script runs only when tide is installed. tide overwrites its settings with the lean style when it is installed, so the settings must be set afterwards. If tide is not installed yet, the script is skipped; run `chezmoi apply` again after installing it.
- The script runs again when `tide-settings.fish` changes.
- After changing the prompt with `tide configure` (or `set -U tide_...`), regenerate the settings from the current machine and commit them:

  ```fish
  for v in (set -U -n | string match -r '^tide_.*'); echo set -U $v (string escape -- $$v); end > (chezmoi source-path)/.chezmoitemplates/tide-settings.fish
  ```

- To change a setting only on one machine, run `set -U tide_...` there after apply. It is overwritten only when `tide-settings.fish` changes.
