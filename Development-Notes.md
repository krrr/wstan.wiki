### Links
* [Active probing](https://nymity.ch/active-probing/)
* [Why auto-ping](http://blog.stephencleary.com/2009/05/detection-of-half-open-dropped.html)
* http://blog.zorinaq.com/my-experience-with-the-great-firewall-of-china/
* [shadowsocks one-time-auth](https://github.com/shadowsocks/shadowsocks-libev/issues/428)

### Wasted bandwidth sample
* WS handshake request: 1 - (342 + 16) / 670 = 45%
* WS handshake reply: 1 - 16 / 166 = 90%
* normal data (per message): 1 - 1448 / 1460 = 0.8%

### OpenShift: when server is behind ws proxy
browser http get:
> b'GET / HTTP/1.1\r\nhost: xxx-krrr.rhcloud.com:8443\r\nuser-agent: ...\r\naccept: ...\r\naccept-language: ...\r\naccept-encoding: ...\r\nconnection: keep-alive\r\nX-Forwarded-For: ...\r\nX-Client-IP: ...\r\nX-Forwarded-Proto: https\r\nX-Forwarded-Host: xxx-krrr.rhcloud.com\r\nX-Forwarded-Port: 8443\r\n\r\n'

wstan http upgrade:
> b'GET / HTTP/1.1\r\nConnection: Upgrade\r\nUpgrade: websocket\r\nSec-WebSocket-Version: 13\r\nSec-WebSocket-Key: MTMtMTQ0NTQ4NTMzODE4NQ==\r\nHost: 127.12.57.1:8080\r\n\r\n'

and sec-key will be changed by the proxy


### TCP随机阻断
现象：建立连接之后在传输了一定量的数据后连接被完全阻断（在服务器抓包发现一直在重传，然后直接放弃，没有发RST。客户端由于协议设计问题会完全卡住）。似乎与端口无关。

每个连接在传输一定量数据（也有可能是一段时间，这里的实验不能区别）后有一定几率会发生以上现象。另外，这个现象可能会完全消失一段时间。

试验方法：
* 通过HTTP协议下载一个2k的文件，重复100次（期间一直tcping服务器）。tcping成功率大于99%，下载成功率约为80%~90%（HTTP服务器和代理服务器是同一个，超时10秒）

* 通过HTTP协议得到一个几字节的404响应，重复100次，tcping和下载成功率都大于99%

探究：
* 对vps所在机房的一个官方测速服务器进行测试，现象相同
* 对另一个不同数据中心的官方测速服务器进行测试，没有此现象
* 利用各种网站测速工具进行下载测试，没有此现象

结论：中国移动在搞鬼

### GFW 明文HTTP随机阻断
只要狗日的墙发现任何端口（测试了80和8080）有明文的HTTP流量，并且经过一番交流后突然变成“无法理解的”（本协议符合WebSocket标准）二进制数据流，就会对接下来建立的连接进行概率性的阻断。就算是个HTTP GET请求也不例外。但是成功建立连接后没有观察到异常。过一段时间没有无法理解的流量发生后又会停止随机阻断。