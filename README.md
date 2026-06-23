# dotfiles — Arch Linux (LinxAura)

My Arch Linux configuration files, powered by [Noctalia](https://github.com/noctalia-dev/noctalia) + [niri](https://github.com/YaLTeR/niri).

## Toolchain

| Category | Software |
|---|---|
| **OS** | Arch Linux |
| **Compositor** | [niri](https://github.com/YaLTeR/niri) (Wayland scrollable-tiling) |
| **Shell** | zsh + oh-my-zsh + [powerlevel10k](https://github.com/romkatv/powerlevel10k) |
| **Terminal** | alacritty + konsole |
| **Panel/Theme** | [Noctalia](https://github.com/noctalia-dev/noctalia) |
| **DM** | sddm + [SilentSDDM](https://github.com/uiriansan/SilentSDDM) |
| **Input** | fcitx5 + rime (雾凇) + [Fluent-fcitx5](https://github.com/Reverier-Xu/Fluent-fcitx5) |
| **FM** | dolphin |
| **Music** | SPlayer |
| **Snapshots** | btrfs assistant |
| **Cursor** | breeze |

### Noctalia plugins

- Screen Recorder
- Timer
- Polkit Agent

## Structure

```
.zshrc                        # Zsh + oh-my-zsh + powerlevel10k
.p10k.zsh                     # Powerlevel10k theme config
.bashrc / .bash_profile       # Bash fallback config
.gitconfig                    # Git user config
config/
├── alacritty/                # Alacritty terminal emulator
├── dolphinrc                 # Dolphin file manager
├── fcitx5/                   # Fcitx5 input method
│   ├── config                # Main config
│   ├── profile               # Input method profile
│   ├── conf/                 # Classic UI (Fluent theme)
│   └── rime/                 # Rime custom config (雾凇)
├── gtk-3.0/                  # GTK3 theme
├── gtk-4.0/                  # GTK4 theme
├── hypr/                     # Hyprland (backup compositor)
├── kdeglobals                # KDE global settings (cursor, etc.)
├── konsolerc                 # Konsole terminal
├── niri/                     # Niri compositor (daily driver)
├── noctalia/                 # Noctalia shell
│   ├── colors.json           # Color scheme
│   ├── plugins.json          # Plugin registry
│   ├── settings.json         # Full settings
│   └── plugins/              # Local plugins
│       ├── screen-recorder/
│       ├── timer/
│       └── polkit-agent/
├── qt6ct/                    # Qt6 theme
├── sddm/                     # SDDM display manager
├── SPlayer/                   # SPlayer music player
├── user-dirs.dirs            # XDG user directories
└── mimeapps.list             # Default applications
```

## Install

```bash
git clone git@github.com:EternityQAQ2/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
# Symlink with GNU stow:
stow -t ~ .
# Or copy manually:
cp .zshrc .p10k.zsh .bashrc .bash_profile .gitconfig ~/
cp -r config/* ~/.config/
sudo cp config/sddm/sddm.conf /etc/sddm.conf
```

## References

- [zsh + oh-my-zsh 配置指南](https://www.haoyep.com/posts/zsh-config-oh-my-zsh/)
- [Shorin Arch Linux Guide](https://github.com/SHORiN-KiWATA/Shorin-ArchLinux-Guide/wiki/)
- [Noctalia v4 Documentation](https://docs.noctalia.dev/v4/)
