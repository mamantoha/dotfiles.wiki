## Kernel settings

`/etc/default/grub`

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash psmouse.synaptics_intertouch=1 mitigations=off"
```

* `psmouse.synaptics_intertouch=1` - to get the TrackPoint and Touchpad to work at the same time.
* `mitigations=off` - disable all optional CPU mitigations in order to improve system performance but potentially putting the hardware at risk

## Intel Graphics UHD 620

The `modesetting` driver causes tearing in some situations. You can install the `xserver-xorg-video-intel` driver instead and enable the "TearFree" option in your configuration file:

`/usr/share/X11/xorg.conf.d/20-intel.conf`

```
Section "Device"
  Identifier "Intel Graphics"
  Driver     "intel"
  Option     "TearFree" "true"
  Option     "DRI" "3"
EndSection
```

## Adjusting Trackpoint sensitivity

`/etc/libinput/local-overrides.quirks`

```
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

## ThinkPad X1 Wireless Touch Mouse

A solution for the slow and laggy mouse in Bluetooth mode.

Do the following:

```console
sudo vim /var/lib/bluetooth/xx\:xx\:xx\:xx\:xx\:xx/yy\:yy\:yy\:yy\:yy\:yy/info
```

where `xx:xx...` is a PC Bluetooth address and `yy:yy...` is the mouse Bluetooth address.

In my case it's `/var/lib/bluetooth/0C\:54\:15\:11\:EA\:94/F6\:1D\:EC\:89\:F6\:3F/info`

It looks like:

```
[General]
Name=ThinkPad X1 Mouse
...
```

Add the section at the end of the file:

```
[ConnectionParameters]
MinInterval=6
MaxInterval=7
Latency=0
Timeout=216
```

Restarted Bluetooth service with:

```console
sudo systemctl restart bluetooth
```

It works!

## References

* <https://wiki.archlinux.org/index.php/Lenovo_ThinkPad_X1_Carbon_(Gen_6)>