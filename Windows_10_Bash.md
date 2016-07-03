## Paths

Path to Bash filesystem: `%localappdata%\Lxss`

Windows file system is at: `/mnt/c`

## Install Git

```
sudo add-apt-repository ppa:git-core/ppa; \
sudo apt-get update; sudo apt-get upgrade -y; sudo apt-get dist-upgrade -y; \
sudo apt-get install -y git
```

## Configure Git

```
git config --global core.autocrlf true
```

## Oh My ZSH

- `sudo apt-get install zsh`
- `sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
- `git clone https://github.com/powerline/fonts.git powerline_fonts`
  - Double click to install `fonts/Meslo/Meslo LG M DZ Regular for Powerline.otf`
- [Install latest release of ConEmu](https://github.com/Maximus5/ConEmu/releases)
  - Configure font. Settings -> Main -> Main console font
  - Configure style. Settings -> Features -> Colors -> Schemes -> `<Solarized (Luke Maciak)>`
- `exec zsh` Launch ZSH

## Update Ubuntu Release

[Update to Xenial](https://github.com/Microsoft/BashOnWindows/issues/482#issuecomment-228089238)

- Must remove password from sudo or terminal will timeout waiting for password.
  - `/etc/sudoers`
- `sudo do-release-upgrade -f DistUpgradeViewNonInteractive -d`
  - Wait a while. Ignore any errors. May have to Ctrl+C and then invoke dpkg to finish package config.
- `sudo dpkg --configure -a`
- `sudo apt-get update; sudo apt-get upgrade -y; sudo apt-get dist-upgrade -y; sudo apt-get autoremove -y`

## Reset Ubuntu (from cmd.exe)

```
lxrun /uninstall /full

lxrun /install /y
```

## Notes

- [ZSH from Source](https://gist.github.com/m45t3r/9790552). Easier to just update Ubuntu to get newer packages.











