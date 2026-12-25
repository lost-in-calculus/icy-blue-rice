# Linux Mint Cinnamon — Icy Blue Rice

My first Linux Mint 22.3 (Cinnamon 6.2) desktop rice dotfiles, built around a clean icy-blue aesthetic, frosted transparency, and a minimal Conky desktop layout.

<img width="1919" height="1196" alt="image" src="https://github.com/user-attachments/assets/799e4aec-d420-4591-8639-7a999ff058be" />


## Setup Overview

| Component | Details |
| :--- | :--- |
| **OS** | Linux Mint 22.3 (Cinnamon 6.2 / Muffin) |
| **Theme / Icons** | Orchis-Dark / Papirus-Dark (Nordic folders) & Colloid |
| **Effects & Extensions** | Blur Cinnamon, gTile, Magic Lamp, Flipper |
| **Wallpaper** | Hidamari (live wallpaper) |
| **Terminal** | Kitty (`#0f2547` background, `0.68` opacity) |
| **Shell / Prompt** | Fish shell + Starship prompt |
| **System Fetch** | Fastfetch (custom blue Linux Mint logo) |
| **Desktop Widget** | Conky (`dock` mode, `below` layer, UTF-8/CJK media titles) |
| **Fonts** | `Dancing Script`, `Ubuntu`, `Noto Sans CJK JP` |

## What's in This Repo

- `conky/` — Clock, quote, live `playerctl` now-playing tracker, and CPU/RAM/NET/BAT monitor
- `kitty/` — Terminal theme, opacity, and font configuration
- `fish/` — Fish shell config
- `fastfetch/` — Custom blue Mint ASCII logo and system info layout
- `starship.toml` — Powerline pill prompt configuration

## Dependencies

To recreate this setup on Linux Mint / Ubuntu:

```bash
sudo apt update && sudo apt install -y conky-all kitty fish playerctl fonts-noto-cjk
