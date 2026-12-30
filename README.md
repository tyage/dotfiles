# dotfiles

## Install

Start with Git and a recent [mise](https://mise.jdx.dev/getting-started.html).
On macOS, install the Xcode Command Line Tools first. Intel Macs also need
[Homebrew](https://brew.sh/) on PATH. On Linux, install zsh and any system
packages you use (e.g. tmux and Neovim) with your distribution's package manager.

```sh
# Skip these two lines if mise is already on PATH.
curl -fsSL https://mise.run | sh
export PATH="$HOME/.local/bin:$PATH"

mise bootstrap --from https://github.com/tyage/dotfiles.git --from-dir ~/.dotfiles
```

Review the proposed links before confirming, especially `~/.gitconfig` (it
contains my Git identity). Back up conflicting files or directories first.
Open a new zsh session after setup.

- `mise.toml` initializes the pinned submodules and links files from `home/`.
  Vim and Neovim share the same directory. Other entries in `~/.config` stay put.
- `mise/conf.d/dotfiles.toml` supplies Node.js and Ruby globally via a link
  in `~/.config/mise/conf.d/`. Your own `~/.config/mise/config.toml` takes precedence.
- On macOS, bootstrap also installs the CLI packages and sets Homebrew zsh
  as the login shell. Apple Silicon uses mise's built-in brew manager.
  Intel Macs use the brew command. Linux keeps its current login shell.

## Migrate from Homesick

Check `git -C ~/.homesick/repos/dotfiles status` and save any local changes
before switching. Run the install above with a fresh `~/.dotfiles` checkout.
mise can repoint existing symlinks. Keep the old checkout until you have
verified the new links and transferred any local edits. Leave
`~/.zshrc-local` in place for machine-specific settings.

## Update

```sh
mise bootstrap --from https://github.com/tyage/dotfiles.git --from-dir ~/.dotfiles --update
```

For dotfiles alone, run these commands in the checkout. Linked files reflect
edits immediately. Applying also updates submodules and creates new links.

```sh
cd ~/.dotfiles
git pull --ff-only
mise dot apply --dry-run
mise dot apply
mise dot status
```
