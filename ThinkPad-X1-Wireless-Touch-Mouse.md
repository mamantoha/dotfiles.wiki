A solution for the slow and laggy mouse in Bluetooth mode.

Do the following:

```console
sudo grep -rnw '/var/lib/bluetooth' -e 'Name=ThinkPad X1 Mouse'
```

```console
sudo vim /var/lib/bluetooth/xx\:xx\:xx\:xx\:xx\:xx/yy\:yy\:yy\:yy\:yy\:yy/info
```

where `xx:xx...` is a PC Bluetooth address and `yy:yy...` is the mouse Bluetooth address.

In my case it's `/var/lib/bluetooth/0C:54:15:11:EA:94/F6:1D:EC:89:F6:44/info`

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
