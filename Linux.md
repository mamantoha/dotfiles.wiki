## Noto Emoji Color fontconfig for Konsole

Usage:

0. Ensure that the Noto fonts are installed on your machine.
1. Install this file to `~/.config/fontconfig/conf.d/99-color-emoji.conf`
2. Run `fc-cache`
3. Restart Konsole.

`~/.config/fontconfig/conf.d/99-color-emoji.conf`

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <match>
    <test name="family"><string>monospace</string></test>
    <edit name="family" mode="append_last" binding="strong">
      <string>Noto Color Emoji</string>
    </edit>
  </match>
</fontconfig>
```

## Meta(Windows) key to open Application Launcher

`vim ~/.config/kwinrc`

```
[ModifierOnlyShortcuts]
Meta=org.kde.plasmashell,/PlasmaShell,org.kde.PlasmaShell,activateLauncherMenu
```

```console
qdbus org.kde.KWin /KWin reconfigure
```