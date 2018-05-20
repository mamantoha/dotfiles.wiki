## PRIME Synchronization on Optimus

Create a new file in `/etc/modprobe.d/nvidia-drm-nomodeset.conf` 

```
sudo vim /etc/modprobe.d/nvidia-drm-nomodeset.conf
```

And make sure the following line is present;

```
options nvidia-drm modeset=1  
```

After update Intramfs,

```
sudo update-initramfs -u
```

and reboot

To check if it (Synchronization) is NOW set or not set use this command:

```
sudo cat /sys/module/nvidia_drm/parameters/modeset
```

Tearing test:

https://www.youtube.com/watch?v=gmHaa5pvpVc