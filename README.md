# toggle-tv

A GNOME system tray app that toggles an HDMI display output on and off.

Useful when you have an HDMI auto-switch that prioritizes your PC over another device (e.g. an Apple TV). Disabling the HDMI output from the PC makes the switch fall back to the other device — no need to physically unplug the cable.

## Requirements

- GNOME on Wayland
- `gnome-monitor-config` (usually packaged as `gnome-monitor-config` or part of `gnome-settings-daemon`)
- Python 3
- GTK 3 + AppIndicator3 (`gir1.2-appindicator3-0.1` on Debian/Ubuntu, `libappindicator-gtk3` on Fedora)
- [AppIndicator GNOME extension](https://extensions.gnome.org/extension/615/appindicator-support/) enabled

## Install

```bash
# Copy the script somewhere on your PATH
cp toggle-tv ~/.local/bin/
chmod +x ~/.local/bin/toggle-tv

# Run it once to generate the config
toggle-tv
```

## Configuration

On first run, an example config is created at `~/.config/toggle-tv/config.json`. Edit it to match your monitor layout.

To find the correct values, run:

```bash
gnome-monitor-config list
```

The config has three sections:

- **`tv_connector`** — the connector name of the display to toggle (e.g. `HDMI-1`)
- **`monitors`** — your always-on monitors (these stay enabled when the TV is off)
- **`tv`** — the TV/display to toggle

Example:

```json
{
  "tv_connector": "HDMI-1",
  "monitors": [
    {
      "connector": "DP-1",
      "mode": "3840x2160@240.000",
      "scale": 1.66667,
      "x": 0,
      "y": 0,
      "primary": true
    },
    {
      "connector": "DP-2",
      "mode": "3840x2160@59.997",
      "scale": 1.66667,
      "x": 2304,
      "y": 0,
      "primary": false
    }
  ],
  "tv": {
    "connector": "HDMI-1",
    "mode": "3840x2160@119.880",
    "scale": 1.66667,
    "x": 4608,
    "y": 0
  }
}
```

Mode IDs need full decimal precision (e.g. `3840x2160@240.000`, not `3840x2160@240`). Use the exact `id` strings from `gnome-monitor-config list`.

## Autostart

To start automatically on login:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/toggle-tv.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=TV Toggle
Comment=System tray toggle for HDMI display output
Exec=toggle-tv
Icon=video-display-symbolic
Terminal=false
X-GNOME-Autostart-enabled=true
EOF
```

## Usage

Click the tray icon to toggle the TV on or off. The icon changes to reflect the current state.

## License

MIT
