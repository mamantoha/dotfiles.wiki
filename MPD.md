```
sudo apt install mpd
```

Edit `~/.config/mpd/mpd.conf`

You will need to specify the music directory: `music_directory`

The audio controller will need to be defined. First, comment the ALSA section:

```
#audio_output {
#       type            "alsa"
#       name            "My ALSA Device"
#       device          "hw:0,0"        # optional
#       mixer_type      "hardware"      # optional
#       mixer_device    "default"       # optional
#       mixer_control   "PCM"           # optional
#       mixer_index     "0"             # optional
#}
```

Then add Pulse Audio below it:

```
audio_output {
        type            "pulse"
        name            "My Pulse Output"
        server          "localhost"             # optional
#       sink            "remote_server_sink"    # optional
}
```

Or PipeWire:

```
audio_output {
        type            "pipewire"
        name            "PipeWire Sound Server"
}
```

```
systemctl --user restart mpd.service
```
