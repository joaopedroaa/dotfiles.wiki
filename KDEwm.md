[i3 and plasma](https://github.com/heckelson/i3-and-kde-plasma)


Write the following into `/usr/share/xsessions/plasma-i3.desktop`


```sh
[Desktop Entry]
Type=XSession
Exec=env KDEWM=/usr/bin/i3 /usr/bin/startplasma-x11
DesktopNames=KDE
Name=Plasma with i3
Comment=Plasma with i3
```