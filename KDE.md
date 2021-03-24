
Display server  

```sh
pacman -S xorg 
```

Display manager 

```sh
pacman -S 
  lightdm
  lightdm-gtk-greeter 
  lightdm-gtk-greeter-settings 
  # xorg-xinit

```


Plasma

```sh
pacman -S
  plasma-meta
  kde-applications
```


```sh
sudo systemctl enable lightdm
# sudo systemctl enable sddm
```