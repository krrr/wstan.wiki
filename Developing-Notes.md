connection loss problem
https://github.com/crossbario/autobahn-python/pull/263
http://blog.stephencleary.com/2009/05/detection-of-half-open-dropped.html

### Wheels
* https://github.com/jpillora/chisel
* https://github.com/covertcodes/multitun

### Wasted bandwidth sample
* WS handshake request: 1 - (342 + 16) / 670 = 45%
* WS handshake reply: 1 - 16 / 166 = 90%
* normal data (per message): 1 - 1448 / 1460 = 0.8%