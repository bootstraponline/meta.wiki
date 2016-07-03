## Paths

Path to Bash filesystem: `%localappdata%\Lxss`

Windows file system is at: `/mnt/c`

## Install Git

```
sudo add-apt-repository ppa:git-core/ppa
sudo apt-get update; sudo apt-get upgrade -y; sudo apt-get dist-upgrade -y
sudo apt-get install -y git
```

## Configure Git

```
git config --global core.autocrlf true
```

## Install ZSH

```bash
# http://launchpad.net/ubuntu/+source/zsh

# sudo apt-get build-dep zsh # this fails :(
sudo apt-get install -y build-essential autoconf yodl libncursesw5-dev texinfo

wget http://www.zsh.org/pub/zsh-5.2.tar.xz
tar -xvf zsh-5.2.tar.xz
cd zsh-5.2

./configure
make
sudo make install
```

## Update Ubuntu Release

Update to Xenial (not working):

- `sudo do-release-upgrade -d`


## Reset Ubuntu

```
lxrun /uninstall /full

lxrun /install /y
```











