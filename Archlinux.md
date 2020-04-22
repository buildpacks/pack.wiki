## Testing PKGBUILD

### Prerequisites

#### Setup an Arch Linux container

```shell
docker run -it --rm archlinux /bin/bash
```

Now inside the container run...

```shell
# setup non-root user
useradd -m archie
passwd archie

# add non-root user to sudoers
pacman -Sy sudo
echo 'archie ALL=(ALL:ALL) ALL' >> /etc/sudoers

# switch to non-root user
su - archie
```

### Install packages

```shell
# setup AUR packaging deps
sudo pacman -Sy git base-devel libffi

# install pack-cli
cd ~
git clone https://aur.archlinux.org/pack-cli.git
cd pack-cli
makepkg -sri

# uninstall pack-cli
sudo pacman -R pack-cli

# install pack-cli-bin
cd ~
git clone https://aur.archlinux.org/pack-cli-bin.git
cd pack-cli-bin
makepkg -sri

# uninstall pack-cli-bin
sudo pacman -R pack-cli-bin
```