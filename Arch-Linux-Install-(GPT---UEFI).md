# Arch Linux Install (GPT / UEFI)

[Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide)

## Check the internet

```sh
ip link
#
wifi-menu
#
ping google.com
```

## Partition the disks

[Partitioning](https://wiki.archlinux.org/index.php/Partitioning)

Liste todos os discos

```sh
fdisk -l
```

```sh
cfdisk /dev/sda
# bios = dos
# uefi = gpt
```

| Nome  | Tamanho | Tipo               |
| ----- | ------- | ------------------ |
| boot  | 500M    | EFI System         |
| swap  | 2G      | Linux swap         |
| /     | \*\*G   | Linux file stystem |
<!-- | /home | \*\*G   | Linux file stystem | -->

```sh
fdisk -l /dev/sda
```

## Format the partitions

```sh
mkswap         /dev/sda2 # swap
mkfs.fat -F32  /dev/sda1 # BIOS
mkfs.ext4      /dev/sda3 # /
# mkfs.ext4    /dev/sda4 # /home

```

## Mount the file systems

```sh
swapon  /dev/sda2               # swap
mount   /dev/sda1 /mnt/boot/efi # BIOS
mount   /dev/sda3 /mnt          # /
# mount /dev/sda4 /mnt/home     # /home

lsblk
```

## Installation

Install essential packages

```sh
nano /etc/pacman.d/mirrorlist
```

## pacstrap /mnt

```sh
pacstrap /mnt
  # Base
  base base-devel

  # Linux
  linux linux-firmware

  # Network
  networkmanager network-manager-applet

  # Grub
  grub efibootmgr
```


## Graphics Driver

```sh
pacstrap /mnt
  # VM
  xf86-video-fbdev

  # Intel
  xf86-video-intel

  # Amd
  xf86-video-amdgpu

  # Nvidia
  nvidia
  nvidia-utils
```



## Configure the system

Fstab

```sh
genfstab -U -p /mnt >> /mnt/etc/fstab
#
cat /mnt/etc/fstab
```

Chroot

```sh
arch-chroot /mnt
```

## Change password

```sh
passwd
```

## Fix pacman key
```sh
sudo pacman -S archlinux-keyring
pacman-key --init
pacman-key --populate archlinux
pacman-key --refresh-keys
```

## Grub

Bios

```sh
grub-install --target=x86_64-efi --bootloader-id=Archlinux --efi-directory=/boot/efi  --recheck

# cp /usr/share/locale/en@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo
```

```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

```sh
exit
# unmount -a
reboot
```


# After Reboot


## Activate Internet
```sh
systemctl enable NetworkManager
```

## Configurar hostname

```sh
echo joaopedro >> /etc/hostname
```

## Configurar usuario e sudo

```sh
# Fast
useradd -m -g users -G wheel joaopedro
echo "joaopedro ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

# Best
useradd -m -g users joaopedro
groupadd sudo
useradd -a -G sudo joaopedro
echo "%sudo ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```







```sh

```




```sh

```












## Update the system clock

<!-- ```sh
timedatectl set-ntp true
timedatectl status
```
or -->

```sh
timedatectl set-timezone America/Sao_Paulo
```

```sh
systemctl enable ntpd
```



## keyboard layout

```sh
ls /usr/share/kbd/keymaps/**/*.map.gz
# or
ls /usr/share/kbd/keymaps/**/*.map.gz | less
```

```sh
loadkeys us-acentos
```


## Configurar localização

Descomente `en_US.UTF-8` e `pt_BR.UTF-8`

```sh
nano /etc/locale.gen
```

```sh
locale-gen
```

```sh
echo LANG=pt_BR.UTF-8 >> /etc/locale.conf
```


