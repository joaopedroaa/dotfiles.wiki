## KDE

Display manager 

```sh
pacman -S xorg
```

wm

```sh
pacman -S
  plasma-meta
  kde-applications
```


```sh
systemctl enable sddm
```

## i3


Display manager 

```sh
pacman -S lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings
```

wm

```sh
pacman -S
  i3-gaps
  i3status
  i3blocks
  dmenu

  picom
  thunar
  nano
```

<!-- ```sh
cp /etc/X11/xinit/xinitrc ~/.xinitrc
nano  ~/.xinitrc
```

```
# exec xterm...
exec i3
``` -->

```sh
startx
```


```sh
systemctl enable lightdm
reboot
```

