# dotfiles — Arch Linux

My Arch Linux configuration files.

## Structure

```
.zshrc                  # Zsh + oh-my-zsh + powerlevel10k
.p10k.zsh               # Powerlevel10k theme config
.bashrc                 # Bash config
.gitconfig              # Git user config
config/
├── hypr/               # Hyprland compositor
├── niri/               # Niri compositor (current daily driver)
├── alacritty/          # Alacritty terminal emulator
├── fcitx5/             # Fcitx5 input method (Chinese)
├── qt6ct/              # Qt6 theme
├── gtk-3.0/            # GTK3 theme settings
├── gtk-4.0/            # GTK4 theme settings
├── user-dirs.dirs      # XDG user directories
└── mimeapps.list       # Default applications
```

## Install

```bash
git clone git@github.com:EternityQAQ2/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
# Symlink files manually or run:
stow -t ~ .
```

Or copy manually:
```bash
cp .zshrc .p10k.zsh .bashrc .gitconfig ~/
cp -r config/* ~/.config/
```

## Key packages

- **WM:** niri (Wayland scrollable-tiling)
- **Shell:** zsh + oh-my-zsh + powerlevel10k
- **Terminal:** alacritty
- **Input:** fcitx5
- **Theme:** qt6ct + GTK settings
