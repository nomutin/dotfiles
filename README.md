# .dotfiles

[![macOS](https://github.com/nomutin/dotfiles/actions/workflows/health-macos.yaml/badge.svg)](https://github.com/nomutin/dotfiles/actions/workflows/health-macos.yaml)
[![Ubuntu](https://github.com/nomutin/dotfiles/actions/workflows/health-ubuntu.yaml/badge.svg)](https://github.com/nomutin/dotfiles/actions/workflows/health-ubuntu.yaml)
[![Distribution Links](https://github.com/nomutin/dotfiles/actions/workflows/deploy-distribution-links.yaml/badge.svg)](https://github.com/nomutin/dotfiles/actions/workflows/deploy-distribution-links.yaml)

```shell
curl https://mise.run | sh
~/.local/bin/mise bs --from https://github.com/nomutin/dotfiles.git --from-dir ~/.dotfiles
```

Settings for:

- [vim](./.config/vim/vimrc) (text editor)
- [tmux](./.config/tmux/tmux.conf) (multiplexer)
- [mise](./.config/mise/config.toml) (CLI manager)
- [kakehashi](./.config/kakehashi/kakehashi.toml) (LSP bridge)

<!-- markdownlint-disable MD033 MD001 -->
<details>

<summary>Archived Configs</summary>

- [ghostty] (terminal emulator)
- [neovim] (text editor)
- [alacritty] (terminal emulator)

</details>

<details>

<summary>Install Individual Configs</summary>

### vim

```bash
curl -fsSL https://nomutin.github.io/dotfiles/.config/vim/vimrc -o ~/.vimrc
```

### tmux

```bash
curl -fsSL https://nomutin.github.io/dotfiles/.config/tmux/tmux.conf -o ~/.tmux.conf
```

</details>
<!-- markdownlint-enable MD033 MD001 -->

[ghostty]: https://github.com/nomutin/dotfiles/blob/bfc67a080f992c79c978a35a8fc454b99db41cfe/.config/ghostty/config.ghostty
[neovim]: https://github.com/nomutin/dotfiles/blob/bfc67a080f992c79c978a35a8fc454b99db41cfe/.config/nvim/init.lua
[alacritty]: https://github.com/nomutin/dotfiles/blob/bfc67a080f992c79c978a35a8fc454b99db41cfe/.config/alacritty/alacritty.toml
