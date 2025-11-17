## Kernel settings

`/etc/default/grub`

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash psmouse.synaptics_intertouch=1 mitigations=off intel_idle.max_cstate=1"
```

* `psmouse.synaptics_intertouch=1` - to get the TrackPoint and Touchpad to work at the same time.
* `mitigations=off` - disable all optional CPU mitigations in order to improve system performance but potentially putting the hardware at risk
* `intel_idle.max_cstate=1` - disables deep sleep states to make the system feel more responsive and avoid latency issues, at the cost of power efficiency.

```console
sudo update-grub
```

## HDR display color calibration

```console
wget https://www.notebookcheck.net/uploads/tx_nbc2/B140QAN02_0.icm
sudo cp B140QAN02_0.icm /usr/share/color/icc/colord
```

Find your display's object path:

```console
colormgr get-devices | sed -rn 's/Object Path:\s*(.*eDP_1.*)/\1/p'
```

And your new color profile object path:

```console
colormgr get-profiles | grep -4 -i B140QAN02
```

And finally activate the profile and set it as the default for this display:

```console
colormgr device-add-profile <device object id> <profile object id>
colormgr device-make-profile-default <device object id> <profile object id>
```

## Wake up after a few seconds of sleep

`/etc/systemd/system/suspendfix.service`

```ini
[Unit]
Description=Fix to prevent the system from waking immediately after suspend
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/bin/bash -c 'grep --silent '^XHC.*disabled' /proc/acpi/wakeup || echo XHC > /proc/acpi/wakeup'
ExecStart=/bin/bash -c 'grep --silent '^GLAN.*disabled' /proc/acpi/wakeup || echo GLAN > /proc/acpi/wakeup'
Type=oneshot
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```console
sudo systemctl status suspendfix.service
```

## Adjusting Trackpoint sensitivity

`/etc/libinput/local-overrides.quirks`

```ini
[Lenovo X1 Carbon 6th Trackpoint]
MatchUdevType=pointingstick
MatchName=*TPPS/2 Elan TrackPoint*
MatchDMIModalias=dmi:*svnLENOVO:*:pvrThinkPadX1Carbon6th*
AttrTrackpointMultiplier=1.30
```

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
## References

* <https://wiki.archlinux.org/index.php/Lenovo_ThinkPad_X1_Carbon_(Gen_6)>