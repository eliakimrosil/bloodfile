# BloodFile

A native GPU file manager written in [Blood](https://blood-lang.org) for Linux/Openbox desktops, built to mirror your existing Thunar configuration, custom actions, and live GTK3/Openbox desktop theme.

## Features

- **Thunar Config Compatibility:** Reads `~/.config/xfce4/xfconf/xfce-perchannel-xml/thunar.xml` at startup (`last-view`, zoom levels, window size, sidebar width, `ThunarLocationButtons` breadcrumbs vs path entry, double-click vs single-click, menubar/statusbar visibility, hidden files).
- **Custom Actions (`uca.xml`):** Parses `~/.config/Thunar/uca.xml` (such as *Open Terminal Here*) and launches actions detached via `std.sys.spawn_io` + `IoChild.detach`.
- **Live Desktop Theme & Icon Integration:** Parses `@define-color` tokens from your active GTK3 theme (`~/.config/gtk-3.0/settings.ini`) and renders crisp HiDPI SVG icons directly from your active icon theme and Adwaita symbolics using Blood's `svg` package uploaded to GPU textures.
- **Native Desktop Chrome:**
  - Flush menubar (`File`, `Edit`, `View`, `Go`, `Help`) with floating dropdown menus
  - Breadcrumb location bar (`Ctrl+L` to edit path) and collapsible live filter (`Ctrl+F`)
  - Borderless Icon View (`Ctrl+1`) and sortable Details View (`Ctrl+2`)
  - Pointer-anchored right-click context menus for both files/folders and empty canvas
  - Copy, Cut, Paste (recursive for folders), Rename, Create Folder/Document, Delete with confirmation, Properties, and GTK3 bookmarks sync

## Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+H` | Toggle hidden files |
| `Ctrl+1` / `Ctrl+2` | Icon View / Details View |
| `Ctrl+L` | Toggle editable location bar |
| `Ctrl+F` | Filter files in current directory |
| `Ctrl+Shift+N` | Create new folder |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `F2` | Rename selected item |
| `Delete` | Delete selected item |
| `Alt+Enter` | Properties |
| `F4` | Open Terminal Here (`uca.xml`) |
| `F5` / `Ctrl+R` | Reload directory |
| `Alt+Left` / `Alt+Right` / `Alt+Up` | Back / Forward / Parent |
| `Backspace` | Parent directory |
| `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Zoom in / out / reset |
| `Ctrl+Q` | Quit |

## Build & Test

Requires Blood (`0.0.27+`), Clang 19+, `lld`, `wgpu-native` v29, and Linux desktop libraries (`xcb`, `xcb-randr`, `xkbcommon`, `wayland-client`, `freetype`, `harfbuzz`, `fontconfig`).

```bash
blood check
blood lint
blood test
blood build -o ./bloodfile
./bloodfile [directory]
```
