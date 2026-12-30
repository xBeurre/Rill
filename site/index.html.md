# Rill — A quiet browser for Linux

Vertical tabs, Spaces, and built-in ad blocking in a native Rust and GTK app that keeps your browsing local.

- Canonical URL: https://xbeurre.github.io/Rill/
- Screenshots: https://xbeurre.github.io/Rill/screenshots.html
- Latest Release: https://github.com/xBeurre/Rill/releases/latest
- Repository: https://github.com/xBeurre/Rill
- License: MIT
- LLMs Directory: https://xbeurre.github.io/Rill/llms.txt

## Keep tabs and chrome out of your way

Browse with a quiet vertical sidebar or switch to horizontal top tabs whenever you prefer. Pin daily sites along the top and group projects into named Spaces so work, reading, and personal tabs stay separate. Reading Mode strips page noise down to clean typography matched to your desktop theme.

- `Ctrl+S` — Toggle vertical tab sidebar
- `Ctrl+Shift+R` — Switch into Reading Mode
- `Ctrl+Shift+H` — Click to hide distracting page elements

## Private by default, quick from the keyboard

Ads and trackers are blocked from the first launch with bundled EasyList and EasyPrivacy rules (15,775 compiled rules). Your history, bookmarks, and Spaces stay strictly on your machine with no account and no telemetry. Press `Ctrl+L` to search open tabs, bookmarks, and Startpage from one keyboard overlay, or press `Esc` on first launch to skip setup.

## Built to feel at home on Linux

- **Native Rust and GTK 3**: Uses WebKitGTK 4.1 directly inside a Rust GTK 3 shell so scrolling, font rendering, system menus, and dark mode follow your Linux desktop naturally.
- **Automatic idle tab sleep**: Background tabs sleep after ten minutes of inactivity to reclaim memory, while tabs playing audio stay awake.
- **Calm first launch in a normal tab**: First run opens inside a regular tab with live theme, layout, and search previews.

## Download & Build from Source

Download verified Linux builds from https://github.com/xBeurre/Rill/releases/latest, or build from source (requires Rust 1.89+, GTK 3, WebKitGTK 4.1, and GStreamer plugins):

```sh
CARGO_TARGET_DIR=target/rill cargo build --release --bin search
./target/rill/release/search
```

## Before you switch

- **Extensions and password managers**: No Chrome Web Store installs, extension popups, full WebExtensions APIs, Bitwarden/1Password add-ons, or passkeys. Simple content-script add-ons can be loaded manually.
- **Linux compatibility**: Prebuilt AppImages target current rolling Linux distributions; building from source links against your system's WebKitGTK. Tested on X11 Openbox and Wayland Sway; KDE, Hyprland, and Omarchy are not yet verified.
- **Video, audio, and streaming sites**: Relies on system GStreamer plugins (`gst-plugins-good` and `gst-libav`). Copy-protected DRM video streams are not supported.
- **Accounts, sync, and windows**: Local-only with no cloud sync; currently runs as a single window organized with Spaces and tabs.
