## Remove node_modules


#### Size
```
find . -name "node_modules" -type d -prune -print | xargs du -chs
```

#### Remove
```
find . -name 'node_modules' -type d -prune -print -exec rm -rf '{}' \;
```

---


- List of commands you use most often
```sh
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -10
```


- Fix ntfs hd
```sh
alias clearhd="sudo ntfsfix -b /dev/sdb1"
```





---


[pkexec chmod 555 /etc/sudoers](https://askubuntu.com/questions/304212/how-to-solve-sudo-etc-sudoers-d-is-world-writable)