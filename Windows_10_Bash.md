## Paths

Path to Bash filesystem: `%localappdata%\Lxss`

Windows file system is at: `/mnt/c`

## Update Git

```
sudo add-apt-repository ppa:git-core/ppa
sudo apt-get update; sudo apt-get upgrade -y; sudo apt-get dist-upgrade -y
```

## Configure Git

```
git config --global core.autocrlf true
```

## Update Ubuntu

Update to Xenial (not working):

- `sudo do-release-upgrade -d`


## Reset Ubuntu

```
lxrun /uninstall /full

lxrun /install /y
```











