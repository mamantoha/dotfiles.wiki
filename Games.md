## Quake Live

`SteamLibrary/steamapps/common/Quake Live/76561198031973048/baseq3/qzconfig.cfg`

```
seta r_mode "-1"
seta r_customwidth "2560"
seta r_customheight "1440"
```

## RetroArch Arch Linux

### Install

```
sudo pamac install retroarch libretro-overlays libretro-shaders retroarch-assets-ozone retroarch-assets-xmb libretro-core-info
```

### Configuration

When you first run RetroArch it will create the user configuration file `~/.config/retroarch/retroarch.cfg`.

Specify local paths in the global configuration file for downloading cores. For example,

```
libretro_directory = "~/.config/retroarch/cores"
libretro_info_path = "~/.config/retroarch/cores/info"
```

### Enabling the Online Updater

You can enable it with a configuration file `~/.config/retroarch/retroarch.cfg`:

```
menu_show_core_updater = "true"
```