# dotfiles

## Install

Requires Git and [mise](https://mise.jdx.dev/getting-started.html).
On Linux, install zsh first. On macOS, install the Xcode Command Line Tools
and, on Intel Macs, [Homebrew](https://brew.sh/).

If migrating from Homesick, save local edits before switching links.

```sh
mise bootstrap --from https://github.com/tyage/dotfiles.git --from-dir ~/.dotfiles
```

Check the Git identity in `~/.gitconfig`. On macOS, setup also changes the login shell to Homebrew zsh.

## Update

```sh
mise bootstrap --from https://github.com/tyage/dotfiles.git --from-dir ~/.dotfiles --update
```
