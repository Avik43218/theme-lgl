# theme-lgl

A monochrome SDDM login theme with a translucent panel, a clock and a session selector.

![Preview of the login screen](assets/Screenshot_20260519_075841.png)

## Requirements

- A Linux system already using SDDM with its Qt 6 greeter.
- Qt Quick, Qt Quick Controls and [Qt5Compat Graphical Effects](https://doc.qt.io/qt-6/qtgraphicaleffects5-index.html). The last module supplies the blur and shadow effects used by `Main.qml`.

On Debian 13 the corresponding QML packages are `qml6-module-qtquick`,
`qml6-module-qtquick-controls`, `qml6-module-qtquick-templates`,
`qml6-module-qtquick-window` and `qml6-module-qt5compat-graphicaleffects`.

The theme displays SDDM’s last user, or “Guest” when that name is empty or
`root`. It has no username picker. Check that this suits your login setup
before enabling it.

## Preview

Run these commands as your regular user in a graphical session.

```sh
git clone https://github.com/Avik43218/theme-lgl.git
cd theme-lgl
sddm-greeter-qt6 --test-mode --theme "$PWD"
```

If your distribution calls the Qt 6 executable `sddm-greeter`, use that name
instead. Close the [test window](https://manpages.debian.org/testing/sddm/sddm-greeter.1.en.html)
after checking the layout. If it shows the fallback theme, check the terminal
for a missing QML module and install it before continuing.

## Install and enable

From the cloned directory, copy the theme files to SDDM’s default theme
directory. If you set a custom `ThemeDir`, use that location instead.

```sh
theme_dir=/usr/share/sddm/themes/theme-lgl
sudo install -d -m 755 "$theme_dir/assets"
sudo install -m 644 Main.qml metadata.desktop preview.jpeg "$theme_dir/"
sudo install -m 644 assets/wallpaper.jpg "$theme_dir/assets/"
```

Note the current theme so you can switch back. In your existing
[SDDM configuration](https://man.archlinux.org/man/sddm.conf.5.en), set
`Current` under `[Theme]` to the directory name. If you have no theme setting,
create `/etc/sddm.conf.d/theme-lgl.conf` with these lines.

```ini
[Theme]
Current=theme-lgl
```

Save your work and reboot to see the login screen. If the old theme still
appears, check whether `/etc/sddm.conf` overrides the drop-in.

To switch back, restore the previous `Current` value or remove the drop-in
you created, then reboot. You can do this from a text console if the greeter
is unavailable.

## License

[MIT](LICENSE)
