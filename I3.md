#### Display server  

```sh
pacman -S xorg 
```

#### Display manager 

```sh
pacman -S 
  lightdm
  lightdm-gtk-greeter 
  lightdm-gtk-greeter-settings 
  # xorg-xinit

```

```sh
sudo systemctl enable lightdm
```


#### WM - I3
```sh
pacman -S
  i3-gaps
  dmenu
  thunar
  nano
```

#### WM - XMONAD
```sh
pacman -S
  xmonad
  xmonad-contrib-git
  xterm
```


