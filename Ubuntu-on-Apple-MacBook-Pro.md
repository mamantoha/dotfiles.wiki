## Installation

https://www.howtogeek.com/187410/how-to-install-and-dual-boot-linux-on-a-mac/
http://www.rodsbooks.com/refind/installing.html#installsh

### Swap fn -> ctrl && alt -> cmd keys

https://github.com/free5lot/hid-apple-patched

```
git clone git@github.com:free5lot/hid-apple-patched.git
cd hid-apple-patched
sudo dkms add .
sudo dkms build hid-apple/1.0
sudo dkms install hid-apple/1.0
```

Then, create file `/etc/modprobe.d/hid_apple.conf`. The following configuration emulates a standard PC layout:

```
options hid_apple fnmode=2
options hid_apple swap_fn_leftctrl=1
options hid_apple swap_opt_cmd=1
options hid_apple rightalt_as_rightctrl=1
options hid_apple ejectcd_as_delete=1
```

Apply the new config file and reboot:

```
sudo update-initramfs -u
```

### Driver for the FacetimeHD (Broadcom 1570) PCIe webcam

https://github.com/patjak/bcwc_pcie

```
git clone git@github.com:patjak/bcwc_pcie.git
```

### Touchpad

```
sudo apt install xserver-xorg-input-mtrack
```

#### Touchpad gestures in Linux KDE

Your user must be in the `input` group:

```
sudo gpasswd -a $USER input
```

Install additional packages:

```
sudo apt install xdotool libinput-tools
```

Install (libinput-gestures)[https://github.com/bulletmark/libinput-gestures]:

```
git clone http://github.com/bulletmark/libinput-gestures
cd libinput-gestures
sudo ./libinput-gestures-setup install
```

Copy default config `/etc/libinput-gestures.conf` to `~/.config/libinput-gestures.conf` and edit:

```
# KDE: Present Windows (current desktop)
gesture swipe up    xdotool key ctrl+F9
```

Run it:

```
libinput-gestures-setup start
libinput-gestures-setup autostart
```
### Fix instant resume after suspend

```
sudo echo "w /proc/acpi/wakeup - - - - XHC1" > /usr/lib/tmpfiles.d/disable-usb-wake.conf

```

### HiDPI

```
spotify --force-device-scale-factor=1.5
```

```
/opt/Gitter/linux64/Gitter --force-device-scale-factor=1.5
```