# Terminal

## Setting up zsh

This setup uses Miniconda, zsh and Oh My Zsh with the `git`, `zsh-autosuggestions` and `zsh-syntax-highlighting` plugins.

With a standard Oh My Zsh installation, clone the two additional plugins into `custom/plugins`.

```sh
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

Add both plugins to the existing list in `~/.zshrc`. Keep any plugins you already use.

```zsh
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

## Linux kernel messages

When debugging, use this command to view the last 200 lines of the kernel log with timestamps.

```sh
dmesg -T | tail -200
```
