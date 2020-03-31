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