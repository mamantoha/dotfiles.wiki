## Prepare

Install Homebrew's dependencies if you have sudo access:

```
sudo pacman -S base-devel
```

Install Ruby 2.6.8

```
pamac install libxcrypt-compat
rbenv install 2.6.8
rbenv shell 2.6.8
```

## Install Homebrew

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## MySQL

Disable system installed MySQL server

```
sudo systemctl disable mysqld.service
sudo systemctl stop mysqld.service
```

Install MySQL via Homebrew

```
brew install MySQL

sudo touch /var/log/mysqld.log
sudo chown user:user /var/log/mysqld.log

sudo mkdir /run/mysqld
sudo chown user:user /run/mysqld

brew services restart mysql
```

```
systemctl --user status homebrew.mysql.service
```

```
ln -s /run/mysqld/mysqld.sock /tmp/mysql.sock
```

Edit `/home/linuxbrew/.linuxbrew/opt/mysql/homebrew.mysql.service`

```
[Unit]
Description=Homebrew generated unit for mysql

[Install]
WantedBy=default.target

[Service]
Type=simple
ExecStart=/home/linuxbrew/.linuxbrew/opt/mysql/bin/mysqld_safe --datadir=/home/linuxbrew/.linuxbrew/var/mysql
Restart=always
WorkingDirectory=/home/linuxbrew/.linuxbrew/var/mysql
```

### Fix autostart

Edit `/usr/lib/tmpfiles.d/mysqld.conf`

```
d /run/mysqld 0755 user user
```

```
systemctl --user enable homebrew.mysql.service

Created symlink /home/user/.config/systemd/user/multi-user.target.wants/homebrew.mysql.service → /home/user/.config/systemd/user/homebrew.mysql.service.
Unit /home/user/.config/systemd/user/homebrew.mysql.service is added as a dependency to a non-existent unit multi-user.target.
```

Fix an error:

```
mv ~/.config/systemd/user/multi-user.target.wants/homebrew.mysql.service ~/.config/systemd/user/default.target.wants/
```