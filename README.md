# MaiN Keyboard – Greek Edition 🇬🇷

A virtual on-screen keyboard for Linux, featuring Greek and US English layouts with automatic keyboard language synchronization for KDE Plasma.

This is an independent fork of the original MaiN Keyboard project, adding Greek keyboard support and bidirectional KDE Plasma integration.

## 📸 Screenshots

![MaiN Keyboard – Greek Layout](screenshots/greek-keyboard.png)

## ✨ Features

- 🇬🇷 Greek QWERTY keyboard layout.
- 🇺🇸 US English QWERTY keyboard layout.
- 🔄 Automatic KDE Plasma keyboard layout synchronization.
- ↔️ Bidirectional synchronization between MaiN Keyboard and KDE.
- 🖥️ Designed for KDE Plasma on Wayland.
- 📏 Adjustable keyboard size.
- 🌫️ Adjustable window opacity.
- 📌 System tray integration.
- 🖥️ Multi-monitor support.

## 🌍 Supported Keyboard Layouts

| Layout | Language |
|---|---|
| US | English (United States) |
| GR | Greek |

Switch between Greek and English directly from the keyboard title bar.

## 🔄 KDE Plasma Integration

MaiN Keyboard synchronizes with KDE Plasma through its keyboard layout D-Bus interface.

Both directions are supported:

- Changing the layout in MaiN Keyboard updates the active KDE keyboard layout.
- Changing the layout using KDE keyboard shortcuts updates MaiN Keyboard.

This means you can switch between Greek and English using either the virtual keyboard or your regular physical keyboard shortcuts.

## 🖥️ Compatibility

- Linux
- KDE Plasma
- Wayland (keyboard window runs through XWayland)
- Arch Linux
- CachyOS

## 📦 Installation

### Arch Linux / CachyOS

#### 1. Install dependencies

```bash
sudo pacman -S python python-pyqt6 python-evdev git
```

#### 2. Clone this repository

```bash
git clone --branch greek-layout-kde-sync https://github.com/0x024B6/maiN-keyboard.git
cd maiN-keyboard
```

#### 3. Build and install

```bash
makepkg -Csi
```

#### 4. Configure permissions

MaiN Keyboard uses `/dev/uinput` to emulate keyboard input.

Make sure your user has access to the input group:

```bash
sudo usermod -aG input "$USER"
```

Log out and log back in for the group membership to take effect.

#### 5. Launch

```bash
main-keyboard
```

You can also launch it from the KDE application menu.

## 🛠️ Troubleshooting

### Greek layout does not appear

Make sure Greek is configured in KDE Plasma:

**System Settings → Keyboard → Layouts**

Enable both:

- English (US)
- Greek

### Permission denied accessing uinput

Check that your user belongs to the input group:

```bash
groups
```

If necessary, add yourself:

```bash
sudo usermod -aG input "$USER"
```

Log out and back in.

## 🤝 Contributions

Contributions, suggestions, bug reports and improvements are welcome!

If you are a Greek Linux user and find something that could be improved, feel free to open an issue or submit a pull request.

## 🙏 Credits

This project is based on the original MaiN Keyboard.

Special thanks to the original developer for creating the foundation of this project.

Greek layout support and KDE Plasma synchronization improvements are maintained in this fork.

## 📜 License

See [LICENSE](LICENSE) for licensing information.