# Install LAMP on Arch

## Update

Check if your system has updates available before run the commands.

```sh
sudo pacman -Syyu
```

## Install

```sh
# Apache
sudo pacman -S apache

# Mysql
sudo pacman -S mysql

# PHP
sudo pacman -S php php-apache

# phpmyadmin
sudo pacman -S phpmyadmin
```
or
```sh
# All
sudo pacman -S apache mysql php php-apache phpmyadmin
```

## Config

### Apache

```sh
sudo gedit /etc/httpd/conf/httpd.conf
```

Comment this line

```sh
#LoadModule unique_id_module modules/mod_unique_id.so
```

Enable and restart

```sh
sudo systemctl enable httpd
sudo systemctl restart httpd
sudo systemctl status httpd
```

or

```sh
sudo systemctl enable httpd && sudo systemctl restart httpd && sudo systemctl status httpd
```

Check if status is _active (running)_

```sh
● httpd.service - Apache Web Server
     Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; vendor preset: disabled)
     Active: active (running)
```

### MySQL

initialize the MariaDB

```sh
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

After enable and start

```sh
sudo systemctl enable mysqld
sudo systemctl start mysqld
sudo systemctl status mysqld
```

or

```sh
sudo systemctl enable mysqld && sudo systemctl start mysqld && sudo systemctl status mysqld
```

Check if status is _active (running)_

```sh
● mariadb.service - MariaDB 10.4.12 database server
     Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: disabled)
     Active: active (running)
```

### PHP

```sh
sudo gedit /etc/httpd/conf/httpd.conf
```

Comment first line and remove the comment from second line

```sh
#LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
```


Add this lines at the bottom

```sh
LoadModule php7_module modules/libphp7.so
AddHandler php7-script php
Include conf/extra/php7_module.conf
```

Create the test file

```sh
sudo nano /srv/http/test.php
```

```php
<?php
  phpinfo();
?>
```

Restart httpd

```sh
sudo systemctl restart httpd
```

### phpmyadmin

```
sudo gedit /etc/php/php.ini
```

Make sure these lines are not commented

```
extension=bz2
extension=mysqli
```

```
sudo gedit /etc/httpd/conf/extra/phpmyadmin.conf
```

```conf
Alias /phpmyadmin "/usr/share/webapps/phpMyAdmin"
<Directory "/usr/share/webapps/phpMyAdmin">
DirectoryIndex index.php
AllowOverride All
Options FollowSymlinks
Require all granted
</Directory>
```

```
sudo gedit /etc/httpd/conf/httpd.conf
```

Add at the end

```
Include conf/extra/phpmyadmin.conf
```

Restart httpd serveice

```
sudo systemctl restart httpd
```

Enjoy :)

## Reference

[tutofox](https://www.tutofox.com/linux/manjaro-install-apache-mariadb-mysql-php-lamp/)
[Samuel Turner](https://samuel-turner.co.uk/installing-composer-in-manjaro/)
