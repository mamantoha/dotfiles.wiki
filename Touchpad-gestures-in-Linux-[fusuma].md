<https://github.com/iberianpig/fusuma>

```console
sudo gpasswd -a $USER input
sudo apt install libinput-tools ruby xdotool
sudo gem install fusuma
```

`~/.config/fusuma/config.yml`

```yml
swipe:
  3:
    left:
      command: 'xdotool key alt+Right'
    right:
      command: 'xdotool key alt+Left'
    up:
      command: 'xdotool key ctrl+F9'
    down:
      command: 'xdotool key ctrt+F9'
  4:
    left:
      command: 'xdotool key ctrl+alt+Right'
    right:
      command: 'xdotool key ctrl+alt+Left'
    up:
      command: 'xdotool key ctrl+F9'
    down:
      command: 'xdotool key ctrl+F9'
pinch:
  in:
    command: 'xdotool keydown ctrl click 4 keyup ctrl'
  out:
    command: 'xdotool keydown ctrl click 5 keyup ctrl'
```

`~/.config/autostart/fusuma.desktop`

```
[Desktop Entry]
Type=Application
Terminal=false
Name=fusuma
Exec=/usr/local/bin/fusuma -d
Comment=multitouch gesture recognizer
```

## Wayland

Requires only replacing `xdotool` with `ydotool` in fusuma conf.

<https://github.com/ReimuNotMoe/ydotool>

```
sudo apt install build-essential cmake git scdoc

git clone git@github.com:ReimuNotMoe/ydotool.git
cd ydotool
mkdir build
cd build
cmake ..
make -j `nproc`
sudo make install

systemctl --user enable ydotool.service
systemctl --user start ydotool.service
```

Starting from version `1.0.1` `ydotool` broke compatibility with `xdotool`.

Available key names
See `/usr/include/linux/input-event-codes.h`

Syntax: `<keycode>:<pressed>`

Examples:

```
ydotool key 97:1 66:1 66:0 97:0 # Ctrl+F8
ydotool key 97:1 67:1 97:0 67:0 # Ctrl+F9
```