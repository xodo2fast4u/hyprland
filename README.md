# Hyprland Desktop

<p align="center">
	<a href="https://archlinux.org/">
		<img src="https://img.shields.io/badge/Arch%20Linux-Desktop-1793D1?logo=archlinux&style=for-the-badge" alt="Arch Linux desktop" />
	</a>
	<a href="https://hypr.land/">
		<img src="https://img.shields.io/badge/Hyprland-0.55%2B-58E1FF?style=for-the-badge" alt="Hyprland 0.55 or newer" />
	</a>
	<a href="https://www.lua.org/">
		<img src="https://img.shields.io/badge/Lua-Configuration-000080?logo=lua&style=for-the-badge" alt="Lua configuration" />
	</a>
	<a href="./LICENSE">
		<img src="https://img.shields.io/badge/License-MIT-2E8B57?style=for-the-badge" alt="MIT License" />
	</a>
</p>

A dark desktop for Hyprland on Arch Linux, built around the keyboard. The setup is split across separate repositories, so you can install or replace the compositor config, Waybar theme, wofi launcher theme, dunst notifications, GTK 3 and GTK 4 themes, and helper scripts independently.

![Desktop screenshot](https://imglink.cc/cdn/sPC5eu-5Yc.png)

## What is included

| Repository                                          | Installs to                   | Purpose                                                             |
| --------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------- |
| [hypr](https://github.com/xodo2fast4u/hypr)         | `~/.config/hypr`              | Hyprland configuration split into Lua modules                       |
| [waybar](https://github.com/xodo2fast4u/waybar)     | `~/.config/waybar`            | Top bar layout and dark and light stylesheets                       |
| [wofi](https://github.com/xodo2fast4u/wofi)         | `~/.config/wofi`              | Application launcher style                                          |
| [dunst](https://github.com/xodo2fast4u/dunst)       | `~/.config/dunst`             | Notification daemon settings                                        |
| [gtk-3.0](https://github.com/xodo2fast4u/gtk-3.0)   | `~/.config/gtk-3.0`           | GTK 3 settings, dark and light CSS, and file manager bookmarks      |
| [gtk-4.0](https://github.com/xodo2fast4u/gtk-4.0)   | `~/.config/gtk-4.0`           | GTK 4 settings and dark and light CSS                               |
| [bin](https://github.com/xodo2fast4u/bin)           | `~/.local/bin`                | Theme switching and volume scripts                                  |
| [sddmxodo](https://github.com/xodo2fast4u/sddmxodo) | `/usr/share/sddm/themes/xodo` | Qt 6 SDDM theme with a clock, session selection, and power controls |

## Requirements

- Arch Linux. The package names and installation notes below use Arch's official repositories.
- Hyprland 0.55 or newer. This configuration uses Hyprland's Lua configuration API. Check the installed version with `hyprctl version`.
- The packages listed in the installation section. The Archinstall profile supplies some of them; the rest are additional packages for this setup.

## Installation

### 1. Install Arch Linux

During installation, choose the **Hyprland** profile in `archinstall` if you want its starting package set. The profile source checked on October 29, 2026 lists:

`hyprland`, `dunst`, `kitty`, `uwsm`, `dolphin`, `wofi`, `xdg-desktop-portal-hyprland`, `qt5-wayland`, `qt6-wayland`, `polkit-kde-agent`, `grim`, `htop`, `nano`, `openssh`, `smartmontools`, `vim`, `wget` and `slurp`.

The profile uses SDDM as its greeter by default. Profile contents can change between archinstall releases.

These packages cover different parts of the desktop:

| Packages                            | Role                                                                                                              |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `hyprland`, `uwsm`                  | Wayland compositor and optional session manager.                                                                  |
| `dolphin`, `kitty`, `wofi`, `dunst` | File manager, terminal, application launcher, and notification daemon. This setup uses Thunar instead of Dolphin. |
| `grim`, `slurp`                     | Screenshot capture and screen region selection.                                                                   |
| `xdg-desktop-portal-hyprland`       | Desktop portal integration, including Hyprland screen capture and sharing.                                        |
| `qt5-wayland`, `qt6-wayland`        | Wayland platform support for Qt 5 and Qt 6 applications.                                                          |
| `polkit-kde-agent`                  | Graphical authentication prompts for applications that request elevated privileges.                               |

You normally do not need to install package dependencies yourself. `pacman` resolves required dependencies while installing a package. Optional features may need separate packages, as with Thunar archives, trash, network backends, and MTP below.

For my install, I chose the `linux-lts` kernel, `Systemd-boot`, `PipeWire` for audio, `power-profiles-daemon` for power profiles, and `ufw` for the firewall. I also added `noto-fonts`, `noto-fonts-extra`, and `ttf-dejavu`. These are installation choices, not requirements for this setup. Configure services such as UFW according to your needs. Installing a firewall package alone does not configure its rules.

Archinstall can install extra packages during setup. I did not use that option and installed the extras for this desktop afterward. Either approach works. Dolphin is in the Hyprland profile, but this setup uses Thunar. Remove Dolphin after installing the Thunar packages listed below.

### 2. Install this setup's additional packages

Update the system:

```bash
sudo pacman -Syu
```

Install the official repository packages used by this setup. Packages already in your profile are left alone by the `--needed` flag:

```bash
sudo pacman -S --needed hyprpaper waybar wofi dunst copyq gnome-keyring kitty thunar grim brightnessctl playerctl wireplumber libnotify pavucontrol htop papirus-icon-theme ttf-jetbrains-mono-nerd thunar-archive-plugin xarchiver p7zip unzip zip unrar gvfs gvfs-mtp
```

Install the appearance packages used by the configuration from the source you normally use:

- A Bibata cursor theme that provides `Bibata-Modern-Ice`.
- The Nordic GTK theme, named `Nordic`.
- The Catppuccin Mocha Lavender GTK theme at `/usr/share/themes/catppuccin-mocha-lavender-standard+default`.

Install both GTK themes before using the dark and light theme toggle.

### 3. Understand the extra Thunar packages

Thunar works as a basic file manager on its own. These optional packages add the integrations used here:

| Packages                                | What they add                                                                                           |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `thunar-archive-plugin` and `xarchiver` | Archive actions in Thunar's context menu and a graphical archive manager to create or extract archives. |
| `p7zip`, `unzip`, `zip`, `unrar`        | Backends for common archive formats. Support varies by format and installed backend.                    |
| `gvfs`                                  | Trash and removable volume support, plus the base for browsing virtual and remote filesystems.          |
| `gvfs-mtp`                              | MTP support for compatible phones and media devices connected over USB.                                 |

For network shares, install the matching GVFS backend, such as `gvfs-smb` for SMB/CIFS shares. `gvfs` alone does not provide every network protocol. `gvfs-mtp` handles file transfer over MTP; it is not Android USB debugging.

The archive plugin adds Thunar's context menu actions. Xarchiver or File Roller provides the graphical archive manager. The format tools `zip`, `unzip`, `p7zip`, and `unrar` are backends, not graphical managers. Installing them alone does not provide Thunar's **Create archive** action. File Roller can use those backends. `unrar` supports extraction, not creating RAR archives.

### 4. Remove Hyprland's generated config, then clone

On its first start, Hyprland creates an example config in `~/.config/hypr` if it does not exist. The setup repository needs that directory, so remove the generated directory before cloning:

```bash
rm -rf ~/.config/hypr
```

This permanently deletes the directory. Run the command only if it contains the generated config and nothing you need to keep. Back up or move personal changes to a different directory first.

My first start had two unexpected behaviors: `Super+V` opened Kitty with stray text in its input, and `Super+Q` did not open Kitty even though it was bound to it. I cleared the text with `Ctrl+U`, installed this setup, and logged out and back in. With this config loaded, `Super+Q` opens Kitty.

Create the directories:

```bash
mkdir -p ~/.local/bin ~/Pictures/Screenshots
```

Clone the repositories:

```bash
git clone https://github.com/xodo2fast4u/hypr ~/.config/hypr
```

```bash
git clone https://github.com/xodo2fast4u/waybar ~/.config/waybar
```

```bash
git clone https://github.com/xodo2fast4u/wofi ~/.config/wofi
```

```bash
git clone https://github.com/xodo2fast4u/dunst ~/.config/dunst
```

```bash
git clone https://github.com/xodo2fast4u/gtk-3.0 ~/.config/gtk-3.0
```

```bash
git clone https://github.com/xodo2fast4u/gtk-4.0 ~/.config/gtk-4.0
```

```bash
git clone https://github.com/xodo2fast4u/bin ~/.local/bin/
```

```bash
chmod +x ~/.local/bin/*.sh
```

### 5. Change the machine-specific values

The configuration was written for one machine. Change these values before the first login:

| File                             | What to change                                                                            |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| `~/.config/hypr/monitors.lua`    | Output name, resolution, and refresh rate. Run `hyprctl monitors` to list outputs.        |
| `~/.config/hypr/hyprpaper.conf`  | Wallpaper path and monitor name. Remove the `wallpaper` block to run without a wallpaper. |
| `~/.config/hypr/programs.lua`    | Terminal, file manager, and launcher commands.                                            |
| `~/.config/hypr/autostart.lua`   | Applications started at login. Remove any you do not use.                                 |
| `~/.config/hypr/keybindings.lua` | Path to `copyq` if it is not at `/usr/bin/copyq`.                                         |
| `~/.config/hypr/input.lua`       | Keyboard layout and touchpad options.                                                     |
| `~/.config/hypr/env.lua`         | Cursor theme name and size.                                                               |
| `~/.config/hypr/permissions.lua` | Paths to screenshot tools if they are not in `/usr/bin` or `/usr/local/bin`.              |
| `~/.config/gtk-3.0/bookmarks`    | File manager bookmarks. Replace the paths or delete the file.                             |

Hyprland loads `hyprland.lua` as its entry point. The file named `hyprland` with no extension in the hypr repository is empty and can be deleted.

### 6. Log in

Log out of your current session, select Hyprland from the display manager, or run `Hyprland` from a TTY.

If something does not start, check the logs:

```bash
cat ~/.cache/hyprland/hyprland.log
journalctl --user -b -e
```

Hyprpaper is not in the archinstall Hyprland profile. This setup uses it for the wallpaper. Without Hyprpaper installed and running, the configured wallpaper will not appear and Hyprland's default background remains visible.

## SDDM login theme

This setup uses [Xodo](https://github.com/xodo2fast4u/sddmxodo), a dark Qt 6 QML theme for SDDM. It has a digital clock, session selector, and power controls. It requires SDDM 0.21 or newer with Qt 6 greeter support. Qt 5 greeters are not supported.

Install the Qt 6 QML dependencies on Arch:

```bash
sudo pacman -S --needed qt6-declarative qt6-svg adwaita-fonts
```

Clone and install the theme:

```bash
git clone https://github.com/xodo2fast4u/sddmxodo.git ~/sddmxodo
sudo install -d /usr/share/sddm/themes/xodo
sudo cp -r ~/sddmxodo/. /usr/share/sddm/themes/xodo/
```

Configure SDDM to use it:

```bash
sudo install -d /etc/sddm.conf.d
printf '[Theme]\nCurrent=xodo\n' | sudo tee /etc/sddm.conf.d/theme.conf
```

Preview the theme before making it the login screen:

```bash
sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/xodo
```

The `/usr/share/sddm/themes/xodo/theme.conf` file controls the wallpaper, font, and color mode. The default mode follows the color scheme reported by Qt. Set `mode=dark`, `mode=light`, or `mode=auto` under `[General]` to choose another behavior. In `auto` mode, `lightFrom` and `darkFrom` set the hours when the palette changes. `background` sets the wallpaper; `backgroundLight` provides a separate wallpaper for light mode.

Changing system display manager settings requires root privileges. Test the greeter before applying the theme, and keep a virtual console available with `Ctrl+Alt+F3` or `Ctrl+Alt+F4` in case the display manager needs recovery.

## Keybindings

The main modifier is `Super`, the Windows key.

| Binding                            | Action                                                  |
| ---------------------------------- | ------------------------------------------------------- |
| `Super+Q`                          | Open the terminal                                       |
| `Super+E`                          | Open the file manager                                   |
| `Super+R`                          | Open the application launcher                           |
| `Super+C`                          | Close the active window                                 |
| `Super+V`                          | Toggle floating for the active window                   |
| `Super+P`                          | Toggle pseudo tiling                                    |
| `Super+J`                          | Toggle split direction                                  |
| `Super+F`                          | Toggle fullscreen                                       |
| `Super+1` to `Super+0`             | Switch to workspace 1 to 10                             |
| `Super+Shift+1` to `Super+Shift+0` | Move the active window to workspace 1 to 10             |
| `Super+Mouse wheel`                | Move between workspaces                                 |
| `Super+Arrow keys`                 | Move focus between windows                              |
| `Super+Shift+Arrow keys`           | Resize the active window                                |
| `Super+Alt+Arrow keys`             | Swap the active window with its neighbor                |
| `Super+S`                          | Show or hide the `magic` special workspace              |
| `Super+Shift+S`                    | Move the active window to the `magic` special workspace |
| `Super+Z`                          | Save a screenshot of the whole screen                   |
| `Super+Shift+Z`                    | Save a screenshot of a selected area                    |
| `Super+Shift+V`                    | Open clipboard history                                  |
| `Super+L`                          | Switch between dark and light theme                     |
| `Super+M`                          | Exit Hyprland                                           |
| `Super+Left mouse drag`            | Move a window                                           |
| `Super+Right mouse drag`           | Resize a window                                         |
| `Escape`                           | Close the launcher                                      |

Volume, microphone, brightness, and media keys are bound too. Three finger touchpad gestures switch workspace when swiping left or right, enter fullscreen when swiping up, and float a window when swiping down.

Screenshots are saved to `~/Pictures/Screenshots`.

## Theme switching

Pressing `Super+L` runs `~/.local/bin/toggle-theme.sh`, which:

1. Switches between dark and light mode and saves the mode in `/tmp`.
2. Replaces the Waybar stylesheet with the matching file in `waybar/styles/`, then reloads Waybar.
3. Runs `toggle-gtk-theme.sh`, which updates the GTK 3 and GTK 4 settings and CSS and replaces the wofi stylesheet.

Dark mode uses the Nordic theme for GTK 3 and Catppuccin for GTK 4. Light mode uses Adwaita.

## Repository layout

Each configuration file has one job:

| File              | Purpose                                                             |
| ----------------- | ------------------------------------------------------------------- |
| `hyprland.lua`    | Loads all other modules                                             |
| `monitors.lua`    | Sets display modes and placement                                    |
| `env.lua`         | Sets environment variables such as the cursor theme                 |
| `autostart.lua`   | Starts applications at login                                        |
| `programs.lua`    | Sets the terminal, file manager, and launcher                       |
| `look.lua`        | Sets gaps, borders, rounding, blur, animations, and workspace rules |
| `input.lua`       | Sets keyboard, touchpad, and gesture options                        |
| `keybindings.lua` | Defines keyboard and mouse bindings                                 |
| `rules.lua`       | Defines window and layer rules                                      |
| `permissions.lua` | Sets permissions for screen capture and related tools               |
| `misc.lua`        | Sets general Hyprland behavior                                      |
| `hyprpaper.conf`  | Sets the wallpaper                                                  |

## Customization

- Change colors in `style.css` inside the Waybar, wofi, dunst, or GTK folders.
- Change the bar layout in `config.jsonc` inside `waybar`.
- Change animations or layout in `look.lua`.
- Add a keybinding in `keybindings.lua`, using the same format as the existing lines.

After editing Hyprland files, reload the configuration with the Hyprland reload command. Restart Waybar or dunst after changing their files.

## Troubleshooting

**Hyprland does not start.** Confirm the version with `hyprctl version`. Versions older than 0.55 cannot load `hyprland.lua`. Then read `~/.cache/hyprland/hyprland.log`.

**The bar is missing.** Run `waybar` in a terminal to see the error. Check that the Waybar configuration is in `~/.config/waybar`.

**Notifications do not appear.** Run `dunst` in a terminal to see the error. Install `libnotify` so `notify-send` works.

**Screenshots fail.** Confirm that `grim` and `slurp` are installed and that `~/Pictures/Screenshots` exists.

**Icons or fonts look wrong.** Confirm that `papirus-icon-theme` and `ttf-jetbrains-mono-nerd` are installed, then restart Hyprland.

**The theme toggle does nothing or the GTK colors do not change.** Confirm that the Nordic and Catppuccin themes are in the expected locations.

**Monitors are in the wrong place.** Run `hyprctl monitors` and update `monitors.lua` with the correct output names.

**Thunar's "Open terminal here" says it could not find a fallback TerminalEmulator.** This setup installs Kitty. Make sure Exo is installed, then set Kitty as the preferred terminal helper in `~/.config/xfce4/helpers.rc`:

```bash
sudo pacman -S --needed exo
mkdir -p ~/.config/xfce4
nano ~/.config/xfce4/helpers.rc
```

Add or update this setting, preserving any other helper settings:

```ini
TerminalEmulator=kitty
```

Test the helper with `exo-open --launch TerminalEmulator`, then restart Thunar with `thunar -q` and reopen it.

**Thunar's "Create archive" says no suitable archive manager was found.** Install a graphical archive manager. The command line format tools listed above are not enough on their own. File Roller works with the installed backends:

```bash
sudo pacman -S --needed file-roller
```

Restart Thunar with `thunar -q`, reopen it, and try the action again. Xarchiver is another graphical archive manager.

## License

This configuration is released under the MIT License.
