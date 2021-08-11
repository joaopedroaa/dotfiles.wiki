- List of commands you use most often
```sh
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -10
```


- Fix ntfs hd
```sh
ntfsfix -b /dev/sdb1
```

- Xinerama stuf
```
grep -i xine /var/log/Xorg.0.log
```


- Size node_modules
```sh
find . -name "node_modules" -type d -prune -print | xargs du -chs
```


- Remove node_modules
```sh
find . -name 'node_modules' -type d -prune -print -exec rm -rf '{}' \;
```

- Change ownership of all files from root to user
```sh
sudo chown userName -R folderFileName
```

- "Failed to init transaction (unable to lock database)" error
```sh
sudo rm /var/lib/pacman/db.lck
```

- change Ethernet kernel driver 

```sh
lspci -v

	Kernel driver in use: r8169
	Kernel modules: r8169, r8168
```

```sh
sudo systemctl stop NetworkManager 
sudo ip link set enp3s0 down
sudo modprobe -r r8168
sudo modprobe -r r8169
sudo modprobe r8169      
sudo ip link set enp3s0 up  
sudo systemctl start NetworkManager 
```


```sh
sudo dmesg | grep r8169

[ 1753.557813] r8169 0000:03:00.0 enp3s0: renamed from eth0
[ 1753.601226] RTL8211E Gigabit Ethernet r8169-0-300:00: attached PHY driver (mii_bus:phy_addr=r8169-0-300:00, irq=MAC)
[ 1753.769996] r8169 0000:03:00.0 enp3s0: Link is Down
[ 1756.084803] r8169 0000:03:00.0 enp3s0: Link is Up - 100Mbps/Full - flow control rx/tx
```

[pkexec chmod 555 /etc/sudoers](https://askubuntu.com/questions/304212/how-to-solve-sudo-etc-sudoers-d-is-world-writable)