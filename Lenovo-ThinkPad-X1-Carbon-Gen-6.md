## Functional keys

`F11` and `F12` buttons are not supported by X server due to keycode number limit.

Remap unsupported keys so that they can be detected and mapped in X using udev hwdb:

`/etc/udev/hwdb.d/90-thinkpad-keyboard.hwdb`

```
evdev:name:ThinkPad Extra Buttons:dmi:bvn*:bvr*:bd*:svnLENOVO*:pn*
 KEYBOARD_KEY_49=prog1
 KEYBOARD_KEY_45=prog2
```

To make the changes take effect:

```console
udevadm hwdb --update
udevadm trigger --sysname-match="event*"
```