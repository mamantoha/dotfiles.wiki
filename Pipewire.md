## Ubuntu 20.04

```console
sudo systemctl disable --global pulseaudio

sudo cp /usr/share/doc/pipewire/examples/systemd/user/pipewire-pulse.service /usr/lib/systemd/user

sudo cp /usr/share/doc/pipewire/examples/systemd/user/pipewire-pulse.socket /usr/lib/systemd/user

sudo systemctl enable --global pipewire-pulse
```

And reboot.

```console
pactl info
...
Server Name: PulseAudio (on PipeWire 0.3.27)
Server Version: 14.0.0
Default Sample Specification: float32le 2ch 48000Hz
Default Channel Map: front-left,front-right
Default Sink: alsa_output.pci-0000_00_1f.3.analog-stereo
Default Source: alsa_input.pci-0000_00_1f.3.analog-stereo
Cookie: e211:a9fc
```

## MPD

`/etc/mpd.conf`

```
audio_output {
        type            "alsa"
        name            "My ALSA Device"
}
```