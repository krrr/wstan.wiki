wstan protocal is based on WebSocket, and every WS message is binary.

`User-Agent <--socks5 or http--> (wstan)Client <--this protocol--> (wstan)Server <---> Target`

_the protocol always use network byte order (big-endian)_

### Encryption
Every WS message is encrypted using AES-128-CTR when SSL disabled. The key is pre-shared and also used by HMAC. The nonce (16bytes) used by client encrypter comes from `Sec-WebSocket-Key` field of WS handshake header by default (compatible mode off). Otherwise `Cookie` field is appended with only one pair: key is `^_[A-Z]$` in regexp and value is base64 encoded nonce. The nonce used by client decrypter coms from ...

### Commands
| Command | Enum |                                           Meaning                                          |
| ------- | ---- | ------------------------------------------------------------------------------------------ |
| CMD_REQ | 0x00 | request the watan server to connect to a target and relay data between wstan client and it |
| CMD_DAT | 0x01 | |
| CMD_RST | 0x02 | reset tunnel, make it able to accept another request                                       |

### Messages
* Request message:

   |          Field        | Length(Bytes) |       Detail       |
   | :-------------------: | :-----------: | ------------------ |
   |          type         |       1       |       CMD_REQ      |
   |        timestamp      |       8       | seconds since epoch (double precision floating point number) |
   | SOCKS5 address header |      var.     | https://en.wikipedia.org/wiki/SOCKS#SOCKS5 |
   |          data         |      var.     | to be sent to target |
   |          HMAC         |      10       | hmac-sha1 of previous parts (leftmost 10 bytes) |

    Request message may be encoded into URI (`http://a.a/encoded-req`; encoding using url-safe base64 (substitutes `-` instead of `+` and `_` instead of `/` in the standard base64 alphabet))when doing WebSocket handshake.

* Data message:

   |          Field        | Length(Bytes) |       Detail       |
   | :-------------------: | :-----------: | ------------------ |
   |          type         |       1       |       CMD_DAT      |
   |          data         |      var.     | to be sent to target (wstan server in this case) or user-agent |

    There is no multiplexing. Once a request is accepted the tunnel (and underlying TCP conn.) will be exclusively used by it.

* Reset message:

   |          Field        | Length(Bytes) |       Detail       |
   | :-------------------: | :-----------: | ------------------ |
   |          type         |       1       |       CMD_RST      |
   |          reason       |      var.     | UTF-8 encoded string; ignored if started with 2 spaces |
   |          HMAC         |       10      | leftmost 10 bytes of hmac-sha1 of previous parts |

    Server can tell client why request is failed using `reason` field. A normal reset's `reason` should only contain spaces.

* Close message: Using close message of WebSocket directly.

### States of tunnel
* --> **IDLE**(initial)
* **IDLE** --REQ-received--> **USING**
* **USING** --RST-sent--> **RESETTING** --RST-received--> **IDLE**
* **USING** --RST-received--> **IDLE**  (a RST will be sent immediately as reply)

