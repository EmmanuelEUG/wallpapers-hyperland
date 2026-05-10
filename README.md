# Wallpaper Picker for Hyprland

A GTK4/libadwaita app to browse and apply animated video wallpapers on Hyprland. Shows thumbnails of your `.mp4` files and applies them live using `mpvpaper`. Optionally syncs the color scheme with [Caelestia](https://github.com/caelestia-dots/shell).

![screenshot placeholder](https://placehold.co/800x400?text=Wallpaper+Picker)

## Features

- Grid view with video thumbnails
- Applies wallpaper instantly on click
- Persists selection across reboots
- Syncs accent colors with Caelestia shell (optional)

## Dependencies

| Package | Purpose |
|---------|---------|
| `python` (3.11+) | Runtime |
| `python-gobject` | GTK4 bindings (`gi` module) |
| `gtk4` | UI toolkit |
| `libadwaita` | GNOME design system |
| `mpvpaper` | Renders video wallpapers |
| `ffmpeg` | Generates thumbnails |
| `caelestia` | Color scheme sync (optional) |

### Arch Linux

```bash
sudo pacman -S python python-gobject gtk4 libadwaita mpvpaper ffmpeg
# optional:
yay -S caelestia-shell
```

## Installation

```bash
# 1. Copy the script
cp wallpaper-picker ~/.local/bin/wallpaper-picker
chmod +x ~/.local/bin/wallpaper-picker

# 2. Put your .mp4 wallpapers here
mkdir -p ~/Videos/wallpapers
# copy your videos into ~/Videos/wallpapers/
```

## Configuration

### Video folder

By default the app reads from `~/Videos/wallpapers`. To change it, edit line 13 of the script:

```python
WALLPAPERS_DIR = Path.home() / "Videos/wallpapers"
```

### Without Caelestia

If you don't use Caelestia, remove (or comment out) this line in `apply_wallpaper()`:

```python
subprocess.Popen(["caelestia", "wallpaper", "-f", str(thumb)])
```

### Python path

On some Arch setups `gi` is not on the default Python path. If you get an import error, check where your `gi` module lives:

```bash
python -c "import gi; print(gi.__file__)"
```

And update line 3 of the script accordingly:

```python
sys.path.insert(0, '/usr/lib/python3.14/site-packages')
```

## Hyprland keybinding

Add to `~/.config/hypr/bindings.conf`:

```
bindd = SUPER SHIFT, W, Wallpaper picker, exec, ~/.local/bin/wallpaper-picker
```

## Hyprland window rules

Add to `~/.config/hypr/hyprland.conf` to make it open as a centered floating window:

```
windowrule = float on,     match:class dev.emma.wallpaper-picker
windowrule = size 980 660, match:class dev.emma.wallpaper-picker
windowrule = center on,    match:class dev.emma.wallpaper-picker
```

## Autostart (persist wallpaper after reboot)

Add to `~/.config/hypr/autostart.conf` to restore the last wallpaper on login:

```bash
exec-once = bash -c 'sleep 2; VIDEO=$(cat ~/.config/wallpaper-picker/current 2>/dev/null); [ -n "$VIDEO" ] && mpvpaper -o "--loop-playlist --no-audio --panscan=1.0" "*" "$VIDEO"'
```

## How it works

1. On launch it scans `~/Videos/wallpapers` for `.mp4` files.
2. Thumbnails are extracted at the 3-second mark via `ffmpeg` and cached in `~/.cache/wallpaper-picker/`.
3. When you click a wallpaper:
   - The path is saved to `~/.config/wallpaper-picker/current`
   - A thumbnail frame is passed to `caelestia wallpaper -f` for color sync
   - The current `mpvpaper` instance is killed and restarted with the new video
