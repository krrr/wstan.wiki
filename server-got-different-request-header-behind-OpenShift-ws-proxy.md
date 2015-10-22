browser:
> b'GET / HTTP/1.1\r\nhost: wst-krrr.rhcloud.com:8443\r\nuser-agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:38.0) Gecko/20100101 Firefox/38.0\r\naccept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8\r\naccept-language: ja,en-US;q=0.7,en;q=0.3\r\naccept-encoding: gzip, deflate\r\nconnection: keep-alive\r\nX-Forwarded-For: 183.246.97.152\r\nX-Client-IP: 183.246.97.152\r\nX-Forwarded-Proto: https\r\nX-Forwarded-Host: wst-krrr.rhcloud.com\r\nX-Forwarded-Port: 8443\r\n\r\n'


our client:
> b'GET / HTTP/1.1\r\nConnection: Upgrade\r\nUpgrade: websocket\r\nSec-WebSocket-Version: 13\r\nSec-WebSocket-Key: MTMtMTQ0NTQ4NTMzODE4NQ==\r\nHost: 127.12.57.1:8080\r\n\r\n'