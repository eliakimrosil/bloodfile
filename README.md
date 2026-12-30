# BloodFile

A native GPU file manager written in [Blood](https://blood-lang.org) for Linux (**Xorg & Wayland**), built to mirror your existing Thunar configuration, custom actions, and live GTK3 desktop theme.

## Features

- **Thunar Config & Custom Actions (`uca.xml`):** Reads `~/.config/xfce4/xfconf/xfce-perchannel-xml/thunar.xml` (`last-view`, zoom levels, window size, sidebar width, `ThunarLocationButtons` breadcrumbs vs path entry, double-click vs single-click, menubar/statusbar visibility, hidden files) and `~/.config/Thunar/uca.xml`.
- **Multi-Selection & Batch Operations:** `Ctrl+Click` toggle, `Shift+Click` range select, `Ctrl+A` select all, batch Copy/Cut/Paste (recursive with cross-device fallback), batch Move to Trash, batch Permanent Delete, and multi-item status bar totals.
- **Freedesktop XDG Trash:** `Delete` safely moves items into `~/.local/share/Trash/{files,info}` with standard `.trashinfo` metadata (percent-encoded `Path=` and local `DeletionDate=`), collision handling, one-click **Restore from Trash**, **Empty Trash**, and `Shift+Delete` for permanent removal.
- **Directory Tabs:** Zero-chrome when 1 tab is open; compact GTK-themed tab bar when 2+ tabs are open (`Ctrl+T`, `Ctrl+W`, `Ctrl+Tab`, middle-click any folder/place, or right-click → *Open in New Tab*).
- **Live Theme, Icon & Directory Watch:** Parses `@define-color` tokens from your active GTK3 theme (`~/.config/gtk-3.0/settings.ini`), renders HiDPI SVG icons from your icon theme + Adwaita symbolics onto GPU textures, and automatically refreshes when external directory changes or GTK theme edits occur.
- **Native Desktop Chrome:** Flush menubar with floating dropdowns, breadcrumb/path toolbar, collapsible filter (`Ctrl+F`), borderless Icon View (`Ctrl+1`, grid-aware arrow navigation) and sortable Details View (`Ctrl+2`), pointer-anchored right-click context menus, Properties, and GTK3 bookmarks sync.

## Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+T` / `Ctrl+W` | New tab / Close tab |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab |
| `Ctrl+A` / `Ctrl+Click` / `Shift+Click` | Select all / Toggle / Range select |
| `Ctrl+H` | Toggle hidden files |
| `Ctrl+1` / `Ctrl+2` | Icon View / Details View |
| `Ctrl+L` | Toggle editable location bar |
| `Ctrl+F` | Filter files in current directory |
| `Ctrl+Shift+N` | Create new folder |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste (single or multi-item) |
| `F2` | Rename selected item |
| `Delete` / `Shift+Delete` | Move to Trash / Delete permanently |
| `Alt+Enter` | Properties |
| `F4` | Open Terminal Here (`uca.xml`) |
| `F5` / `Ctrl+R` | Reload directory |
| `Alt+Left` / `Alt+Right` / `Alt+Up` | Back / Forward / Parent |
| `Backspace` | Parent directory |
| `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Zoom in / out / reset |
| `Ctrl+Q` | Quit |

## Install on Arch Linux (`x86_64` & `aarch64`)

A self-contained `PKGBUILD` (downloading verified Blood `0.0.27` and `wgpu-native` v29.0.1.1 archives) is included:

```bash
git clone https://github.com/eliakimrosil/bloodfile && cd bloodfile
makepkg -si
```

> **Note:** Blood's Linux GPU renderer uses Vulkan (`vulkan-icd-loader` + a Vulkan driver such as `vulkan-intel`, `vulkan-radeon`, `nvidia-utils`, or `vulkan-swrast`). On `x86_64`, Blood requires an `x86-64-v3`/AVX2 CPU.

## Manual Build & Test

```bash
# Install Arch dependencies (+ your Vulkan driver)
sudo pacman -S clang lld libxcb libxkbcommon wayland freetype2 harfbuzz fontconfig vulkan-icd-loader xdg-utils adwaita-icon-theme

# Install Blood toolchain
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# Install wgpu-native v29 into /usr/local/{include/webgpu,lib} and run sudo ldconfig, then:
blood check
blood lint
blood test
blood build -o ./bloodfile
./bloodfile [directory]
```
