# niri + DankMaterialShell configuration

Personal desktop configuration backup for [niri](https://github.com/YaLTeR/niri) and DankMaterialShell (DMS).

## Contents

- `niri/config.kdl`: main niri compositor configuration (input, outputs, layout, cursor, environment, workspaces, autostart, window rules, and keybindings).
- `niri/dms/`: DMS-managed drop-in configs included by `niri/config.kdl`:
  - `alttab.kdl`: recent-windows highlight corner radius.
  - `animations.kdl`: animation springs and curves.
  - `binds.kdl`: DMS binds drop-in (currently empty; custom binds live in `niri/config.kdl`).
  - `colors.kdl`: dynamic color theme tokens.
  - `cursor.kdl` / `outputs.kdl`: empty placeholders.
  - `input.kdl`: mouse and touchpad overrides managed by DMS.
  - `layout.kdl`: gaps, borders, corner radius, and notification screencast privacy rule.
  - `windowrules.kdl`: per-app floating/maximized/workspace rules managed by DMS.
  - `wpblur.kdl`: backdrop blur layer rule for `dms:blurwallpaper`.
- `dms/`: DMS preferences, display profiles, clipboard settings, sanitized plugin settings, plugin lock metadata, and `quickCapture` metadata.

Backup files (`config.kdl.backup*`, `settings.json.bak*`), DMS package-update snapshots (`updatesSnapshot`), runtime state files (`.changelog-*`, `.firstlaunch`), plugin source repositories (`.repos`), and machine-specific wallpaper paths (`lockScreenWallpaperPath`) are omitted or sanitized. `plugins.lock.json` records the source repository and pinned commit for reinstalling plugins.

## Workspaces

Three persistent named workspaces are configured:

| Index | Name | Notes |
| --- | --- | --- |
| `1` | `work` | `com.nousresearch.hermes` (maximized), `orca-ide` |
| `2` | `chat` | Default focus 3s after startup; `QQ` image viewer floats here |
| `3` | `sth` | `rustdesk` (floating), `steam` |

## Keybindings

`Mod` refers to the Super (Windows) key. You can also press `Mod+Shift+/` inside niri to open the DMS keybinds overlay.

### DMS & Applications

| Shortcut | Action |
| --- | --- |
| `Mod+S` | Toggle DMS Spotlight launcher |
| `Mod+E` | Open file manager (`nautilus`) |
| `Mod+B` | Open browser (`google-chrome-stable`) |
| `Mod+Return` | Open terminal (`kitty`) |
| `Mod+L` | Lock screen |
| `Mod+V` | Toggle clipboard history |
| `Mod+A` | Toggle DMS control center |
| `Mod+N` | Toggle notifications center |
| `Mod+I` | Focus or toggle DMS settings |
| `Mod+Shift+X` | Toggle power menu |
| `Ctrl+Shift+Escape` | Focus or toggle process list |
| `Mod+Shift+W` | Toggle DMS window rules panel |
| `Mod+Shift+/` (`Mod+Shift+Slash`) | Toggle niri keybinds cheat sheet |

### Workspaces & Overview

| Shortcut | Action |
| --- | --- |
| `Mod+Tab` | Switch to previous workspace |
| `Mod+Alt+Up` / `Mod+Alt+Down` | Focus workspace up / down |
| `Mod+Ctrl+Shift+Up` / `Mod+Ctrl+Shift+Down` | Move current column to workspace up / down |
| `Mod+1` / `Mod+2` / `Mod+3` | Focus workspace `1` (`work`) / `2` (`chat`) / `3` (`sth`) |
| `Mod+Shift+1` / `Mod+Shift+2` / `Mod+Shift+3` | Move current column to workspace `1` / `2` / `3` |
| `Mod+O` / `Mod+Space` | Toggle niri overview |

### Window & Column Management

| Shortcut | Action |
| --- | --- |
| `Mod+Q` / `Alt+F4` | Close focused window |
| `Mod+W` | Maximize column |
| `Mod+F` | Toggle fullscreen window |
| `Mod+T` | Toggle floating mode |
| `Mod+C` | Center current column |
| `Mod+X` | Toggle column tabbed display |
| `Mod+R` / `Mod+/` (`Mod+Slash`) | Cycle preset column widths (`0.25`, `0.5`, `0.75`, `1.0`) |
| `Mod+[` / `Mod+]` (`BracketLeft` / `BracketRight`) | Decrease / increase column width by 10% |
| `Mod+Shift+[` / `Mod+Shift+]` | Decrease / increase window height by 10% |
| `Mod+-` / `Mod+=` (`Minus` / `Equal`) | Consume or expel window left / right |
| `Mod+Left` / `Mod+Right` | Focus column left / right |
| `Mod+Up` / `Mod+Down` | Focus window up / down |
| `Mod+Shift+Left` / `Mod+Shift+Right` | Move column left / right |
| `Mod+Shift+Up` / `Mod+Shift+Down` | Move window up / down |

### Mouse Wheel

All wheel bindings use `cooldown-ms=30`.

| Shortcut | Action |
| --- | --- |
| `Mod+WheelScrollUp` / `Mod+WheelScrollDown` | Focus workspace up / down |
| `Mod+Shift+WheelScrollUp` / `Mod+Shift+WheelScrollDown` | Focus column left / right |

### Screenshots

| Shortcut | Action |
| --- | --- |
| `Mod+Shift+S` | DMS screenshot |
| `Ctrl+Alt+A` | DMS screenshot (draw/annotate mode) |
| `Print` | DMS screenshot |
| `Ctrl+Print` | DMS full-screen screenshot |
| `Alt+Print` | DMS active-window screenshot |

### Audio, Media & Brightness

All media and brightness bindings work while locked (`allow-when-locked=true`).

| Shortcut | Action |
| --- | --- |
| `XF86AudioRaiseVolume` | Volume +3% |
| `XF86AudioLowerVolume` | Volume -3% |
| `XF86AudioMute` | Toggle audio mute |
| `XF86AudioMicMute` | Toggle microphone mute |
| `XF86AudioPlay` / `XF86AudioPause` | Play / pause media (MPRIS) |
| `XF86AudioPrev` / `XF86AudioNext` | Previous / next track (MPRIS) |
| `XF86MonBrightnessUp` / `XF86MonBrightnessDown` | Screen brightness +5% / -5% |

## Restore

1. Back up your existing `~/.config/niri/` and `~/.config/dms/` directories.
2. Copy `niri/` to `~/.config/niri/` and `dms/` to `~/.config/dms/`.
3. Ensure DMS starts with niri (e.g. symlink `~/.config/systemd/user/niri.service.wants/dms.service -> /usr/lib/systemd/user/dms.service`).
4. Validate niri configuration with `niri validate`, then reload niri and restart DMS.
5. Review `niri/config.kdl` (`output "eDP-1"` / `output "eDP-2"`) and `dms/monitors.json` before using on another machine; they default to `2560x1600@240` at `1.5` scale.
