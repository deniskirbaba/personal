# Терминал

## Настройка zsh

Исходный набор — Miniconda, zsh и Oh My Zsh с плагинами `git`, `zsh-autosuggestions` и `zsh-syntax-highlighting`.

Для стандартной установки Oh My Zsh два дополнительных плагина можно скачать в каталог `custom/plugins`.

```sh
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

После установки добавьте оба плагина в существующий список в `~/.zshrc`, сохранив остальные записи.

```zsh
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

## Сообщения ядра Linux

Последние 200 строк с временными метками удобно посмотреть при отладке.

```sh
dmesg -T | tail -200
```
