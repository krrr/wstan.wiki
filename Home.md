## Ubuntu service config (/etc/init/wstan.conf)
```
description     "wstan server"

start on runlevel [2345]
stop on runlevel [!2345]

exec wstan ...
```
log location: `/var/log/upstart/`

## Problems
* can't prevent attacker from modifying cipher text (only request frame has HMAC; data frame has no sequence number)
* client can't tell fake server (this would take a extra RTT; SSL combined authentication with key exchanging)
* server may fail to tell fake client (remember reused nonce and timestamp is not enough)
* fails if system clock of client and server is out of sync (the worst situation: your OpenVZ VPS has wrong time and you can't even change it)
* exchanging of encryption nonce is complicated and badly designed