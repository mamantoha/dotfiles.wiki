```
sudo apt install mpd paprefs
```

```
sudo ln -s /usr/lib/pulse-13.99.1 /usr/lib/pulse-13.99
```

Click the "Network Server" tab, then check the "Enable network access to local sound devices" box, and finally check the "Don't require authentication" box. 

Edit `/etc/mpd.conf`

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

```
sudo systemctl restart mpd.service
```
