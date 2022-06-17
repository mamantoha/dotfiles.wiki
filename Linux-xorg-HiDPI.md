### Second screen

The laptop screen has resolution ` 2560x1440` and DPI 144.

Scaling on the second screen:

```
xrandr --output HDMI1 --mode 1920x1080 --scale 1.4x1.4
```

### Programs

```
spotify --force-device-scale-factor=1.5
```

```
/opt/Gitter/linux64/Gitter --force-device-scale-factor=1.5
```

```
GDK_SCALE=2 steam
```

```
QT_SCALE_FACTOR=1.5 /opt/viber/Viber
```