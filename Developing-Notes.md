### Links
* [Active probing](https://nymity.ch/active-probing/)
* [Why auto-ping](http://blog.stephencleary.com/2009/05/detection-of-half-open-dropped.html)

### Wheels
* https://github.com/jpillora/chisel
* https://github.com/covertcodes/multitun

### Wasted bandwidth sample
* WS handshake request: 1 - (342 + 16) / 670 = 45%
* WS handshake reply: 1 - 16 / 166 = 90%
* normal data (per message): 1 - 1448 / 1460 = 0.8%

### OpenShift: when server is behind ws proxy
browser:
> b'GET / HTTP/1.1\r\nhost: xxx-krrr.rhcloud.com:8443\r\nuser-agent: ...\r\naccept: ...\r\naccept-language: ...\r\naccept-encoding: ...\r\nconnection: keep-alive\r\nX-Forwarded-For: ...\r\nX-Client-IP: ...\r\nX-Forwarded-Proto: https\r\nX-Forwarded-Host: xxx-krrr.rhcloud.com\r\nX-Forwarded-Port: 8443\r\n\r\n'

our client:
> b'GET / HTTP/1.1\r\nConnection: Upgrade\r\nUpgrade: websocket\r\nSec-WebSocket-Version: 13\r\nSec-WebSocket-Key: MTMtMTQ0NTQ4NTMzODE4NQ==\r\nHost: 127.12.57.1:8080\r\n\r\n'

and src-key will be changed by the proxy