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

## Install ZSH

Based on [this gist](https://gist.github.com/m45t3r/9790552)

```bash
# Look at `debian\rules` from the Ubuntu debian tar. `zsh_5.2-3ubuntu1.debian.tar.xz`
# http://launchpad.net/ubuntu/+source/zsh

# sudo apt-get build-dep zsh # this fails :(
sudo apt-get install -y build-essential autoconf yodl libncursesw5-dev texinfo

# Note that ./Util/preconfig from the src repo fails on Windows Bash so use the tar release.
wget http://www.zsh.org/pub/zsh-5.2.tar.xz
tar -xvf zsh-5.2.tar.xz
cd zsh-5.2

./configure \
    --prefix=/usr \
    --mandir=/usr/share/man \
    --bindir=/bin \
    --infodir=/usr/share/info \
    --enable-maildir-support \
    --enable-max-jobtable-size=256 \
    --enable-etcdir=/etc/zsh \
    --enable-function-subdirs \
    --enable-site-fndir=/usr/local/share/zsh/site-functions \
    --enable-fndir=/usr/share/zsh/functions \
    --with-tcsetpgrp \
    --with-term-lib="ncursesw tinfo" \
    --enable-cap \
    --enable-pcre \
    --enable-readnullcmd=pager \
    --enable-custom-patchlevel=Debian \
    --enable-additional-fpath=/usr/share/zsh/vendor-functions,/usr/share/zsh/vendor-completions \
    --disable-ansi2knr \
    --disable-dynamic \
    --enable-ldflags=-static \
    --disable-dynamic-nss \
    LDFLAGS="-Wl,--as-needed -g -Wl,-Bsymbolic-functions -Wl,-z,relro"

make -j4
make check # 37 successful test scripts, 2 failures, 8 skipped

sudo make install # fails :(

# Use ZSH by default
sudo sh -c "echo /bin/zsh >> /etc/shells"
chsh -s /bin/zsh
```

## Oh My ZSH

- `sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
- `env zsh` Launch ZSH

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












