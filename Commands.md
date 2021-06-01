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


[pkexec chmod 555 /etc/sudoers](https://askubuntu.com/questions/304212/how-to-solve-sudo-etc-sudoers-d-is-world-writable)