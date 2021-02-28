# About the server:
Server set up by Harry Wang ([Harry813](https://github.com/Harry813))
## Basic Info:

**System:** Debian 10 x64

**Core:** 1 CPU

**Capacity:**</u> 55GB SSD

**Memory:** 2048MB

**Bandwidth:** 2000GB

**IP address:** 192.248.164.28

**Username:** root

**Password:** Xy2{Z3%2L7f,wvhh

## Framework:

Nginx

PHP 7.4 with OPcache

### MySQL 8.0

* **DB Username:** root
* **DB Password:** grouph

phpMyAdmin

### setup code:

`wget -c http://mirrors.linuxeye.com/oneinstack-full.tar.gz && tar xzf oneinstack-full.tar.gz && ./oneinstack/install.sh --nginx_option 1 --php_option 9 --phpcache_option 1 --phpmyadmin  --db_option 1 --dbinstallmethod 2 --dbrootpwd grouph --reboot `