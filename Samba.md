## Creating an anonymous share

`/etc/samba/smb.conf`

```
[global]
  workgroup = MYGROUP
  server string = Samba Server
  server role = standalone server
  security = user
  map to guest = bad user
  guest account = nobody

[public]
   path = /mnt/disk/share
   public = yes
   only guest = yes
   writable = yes
   printable = no
```

## Links

- https://wiki.archlinux.org/title/samba