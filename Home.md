## Ubuntu service config (/etc/init/wstan.conf)
```
description     "wstan server"

start on runlevel [2345]
stop on runlevel [!2345]

exec wstan ...
```
log location: `/var/log/upstart/`