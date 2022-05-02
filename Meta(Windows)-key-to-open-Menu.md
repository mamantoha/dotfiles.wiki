`vim ~/.config/kwinrc`

```
[ModifierOnlyShortcuts]
Meta=org.kde.plasmashell,/PlasmaShell,org.kde.PlasmaShell,activateLauncherMenu
```

```console
qdbus org.kde.KWin /KWin reconfigure
```