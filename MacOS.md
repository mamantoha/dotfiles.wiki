## Setup

### Install [Homebrew](https://docs.brew.sh/)

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

### Install [Oh My Zsh](https://ohmyz.sh/)

```
brew install zsh tmux
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

### Install [anyenv](https://github.com/anyenv/anyenv)

```
brew install anyenv
anyenv install rbenv
rbenv install 2.7.5

mkdir -p $(anyenv root)/plugins
git clone https://github.com/znz/anyenv-update.git $(anyenv root)/plugins/anyenv-update
anyenv update
```

### Install python

```
brew install python
sudo easy_install pip
pip install --user git+git://github.com/powerline/powerline
```


### Fix item2

```
# A xterm-256color based TERMINFO that adds the escape sequences for italic.
#
# Install:
#
#   tic -o ~/.terminfo xterm-256color.terminfo
#
#   Note: by writing to the home folder, we override the default 256color theme.
#   We could instead save this as another name, but that would report a terminal
#   that an ssh host does not understand, which causes issues with the delete key.
#
# Usage:
#
#   export TERM=xterm-256color
#
xterm-256color|xterm with 256 colors and italic,
	sitm=\E[3m, ritm=\E[23m,
	use=xterm-256color,
```

## Useful commands

Check DNS:

```
scutil --dns | grep 'nameserver\[[0-9]*\]'
```

Set DNS

```
networksetup -setdnsservers Wi-Fi 1.1.1.1
```

## Applications

* https://github.com/gnachman/iTerm2
* https://github.com/p0deje/Maccy
* https://github.com/pqrs-org/Karabiner-Elements
* https://github.com/rxhanson/Rectangle
* https://github.com/Tunnelblick/Tunnelblick