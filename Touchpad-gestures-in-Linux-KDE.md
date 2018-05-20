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
