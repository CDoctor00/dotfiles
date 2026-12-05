# Applications

Complete list of applications used in this setup, grouped by category.

This is the human-readable, categorized view. The authoritative, machine-generated package lists — kept in sync with the actual system by `./scripts/sync.sh --packages-only` — live in [`packages/packages.txt`](../packages/packages.txt) (official) and [`packages/aur-packages.txt`](../packages/aur-packages.txt) (AUR). If this file and those lists ever disagree, the `.txt` files reflect what's actually installed.

Packages marked `(AUR)` come from the Arch User Repository; everything else is in the official repos.

## Contents

- [Desktop Environment](#desktop-environment)
- [Terminal & Shell](#terminal--shell)
- [Development](#development)
- [System Tools](#system-tools)
- [Communication & Productivity](#communication--productivity)
- [Multimedia](#multimedia)
- [Gaming](#gaming)
- [System & Utilities](#system--utilities)

---

## Desktop Environment

| Application         | Package           | Description                                          |
| ------------------- | ----------------- | ---------------------------------------------------- |
| Window Manager      | `hyprland`        | Wayland compositor with tiling and floating support  |
| Wallpaper           | `hyprpaper`       | Wallpaper manager for Hyprland                       |
| Lock Screen         | `hyprlock`        | Screen locker for Hyprland                           |
| Night Light         | `hyprsunset`      | Blue light filter (similar to redshift)              |
| Authentication      | `hyprpolkitagent` | Polkit authentication agent for Hyprland             |
| App Launcher        | `rofi`            | Application launcher (using adi1090x type-2 style-1) |
| Power Menu          | `rofi`            | Power menu (using adi1090x type-2 style-7)           |
| Logout Menu         | `rofi`            | Logout/power menu                                    |
| Status Bar          | `waybar`          | Modular status bar for Wayland                       |
| Notification Daemon | `dunst`           | Lightweight notification manager                     |
| Display Manager     | `sddm`            | Login manager with silent theme                      |

---

## Terminal & Shell

| Application       | Package     | Description                                             |
| ----------------- | ----------- | ------------------------------------------------------- |
| Terminal          | `kitty`     | GPU-accelerated terminal with Nerd Font support         |
| Shell             | `bash`      | Default shell with custom `.bashrc` and `.bash_profile` |
| Text Editor (TUI) | `nano`      | Terminal text editors                                   |
| System Info       | `fastfetch` | System info fetch tool with a custom Nord-themed layout |

---

## Development

| Application     | Package                     | Description                        |
| --------------- | --------------------------- | ---------------------------------- |
| Code Editor     | `vscode`                    | Primary editor, synced via account |
| Database Client | `dbeaver`                   | Universal database client          |
| SQLite Browser  | `sqlitebrowser`             | Lightweight SQLite viewer          |
| Containers      | `docker` + `docker-compose` | Containerization                   |
| Go              | `go`                        | Go programming language toolchain  |
| API Client      | `bruno` (AUR)               | HTTP and GraphQL client            |
| Version Control | `git`                       | Source control                     |

---

## System Tools

| Application       | Package           | Description                               |
| ----------------- | ----------------- | ----------------------------------------- |
| File Manager      | `thunar`          | Graphical file manager                    |
| File Sharing      | `localsend` (AUR) | Cross-platform local network file sharing |
| Archive Manager   | `unzip`           | Archive extraction                        |
| Clipboard Manager | `clipse` (AUR)    | TUI clipboard manager with image preview  |
| Screenshot        | `hyprshot`        | Screenshot tool for Hyprland              |
| Media Key Control | `playerctl`       | Media key bindings (play/pause/next/prev) |

---

## Printing & Scanning

| Application     | Package                 | Description                                                |
| --------------- | ----------------------- | ---------------------------------------------------------- |
| Print Server    | `cups` + `cups-filters` | Print system and filters                                   |
| HP Drivers      | `hplip`                 | Official HP driver (printing, scanning, `hp-setup`)        |
| Scanner Backend | `sane` + `sane-airscan` | Scanner support, driverless eSCL/WSD scanning over network |
| Scan GUI        | `simple-scan`           | Simple graphical scanning app                              |
| Printer Setup   | `system-config-printer` | Graphical printer configuration                            |
| Discovery       | `avahi` + `nss-mdns`    | mDNS network printer/scanner discovery                     |

---

## Communication & Productivity

| Application      | Package            | Description                    |
| ---------------- | ------------------ | ------------------------------ |
| Browser          | `firefox`          | Primary web browser            |
| Discord          | `discord`          | Voice and text chat            |
| Telegram         | `telegram-desktop` | Messaging client               |
| Password Manager | `bitwarden`        | Password manager client        |
| Notes            | `obsidian`         | Knowledge base and note-taking |

---

## Multimedia

| Application   | Package               | Description                             |
| ------------- | --------------------- | --------------------------------------- |
| Video Player  | `vlc`                 | Primary video player with codec support |
| Image Viewer  | `loupe`               | Image Viewer by GNOME suite             |
| Music         | `spotify` (AUR)       | Music streaming                         |
| Spotify Theme | `spicetify-cli` (AUR) | Spotify customization via Marketplace   |
| Audio Control | `pavucontrol`         | PulseAudio/Pipewire volume control      |

---

## Gaming

| Application              | Package                           | Description                                                 |
| ------------------------ | --------------------------------- | ----------------------------------------------------------- |
| Game Launcher            | `steam`                           | Steam client (needs `[multilib]`, enabled by `install.sh`)  |
| Game Launcher (Epic/GOG) | `heroic-games-launcher-bin` (AUR) | Open-source launcher for Epic, GOG and Amazon libraries     |
| Performance Overlay      | `mangohud`                        | In-game HUD (FPS, frametime, CPU/GPU/memory), custom config |
| Game Optimizer           | `gamemode`                        | Applies performance tweaks while a game is running          |
| Vulkan Diagnostics       | `vulkan-tools`                    | `vulkaninfo`, `vkcube` and other Vulkan utilities           |

---

## System & Utilities

| Application          | Package                                     | Description                       |
| -------------------- | ------------------------------------------- | --------------------------------- |
| System Monitor       | `btop`                                      | Resource monitor with graph view  |
| System Monitor (TUI) | `htop`                                      | Classic process viewer            |
| Disk Health          | `smartmontools`                             | Disk health monitoring            |
| Font Manager         | `font-manager`                              | Graphical font browser            |
| Network              | `networkmanager` + `network-manager-applet` | Network management                |
| Bluetooth            | `bluez` + `bluetui` (AUR)                   | Bluetooth support and TUI manager |
| Dotfiles             | `stow`                                      | Symlink manager for dotfiles      |
| Audio Routing        | `wireplumber`                               | Session manager for Pipewire      |
| Audio Server         | `pipewire`                                  | Modern audio server               |
