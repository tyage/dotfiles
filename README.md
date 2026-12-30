# dotfiles

## Install

Requires Git and [mise](https://mise.jdx.dev/getting-started.html) 2026.12.18+.
Install zsh on Linux or the Xcode Command Line Tools on Apple Silicon Macs.

```sh
mise bootstrap --from https://github.com/tyage/dotfiles.git --from-dir ~/.dotfiles
```

Check the Git identity in `~/.gitconfig`. On macOS, setup also changes the login shell to Homebrew zsh.

## Update

```sh
mise bootstrap --from https://github.com/tyage/dotfiles.git --from-dir ~/.dotfiles --update
```
