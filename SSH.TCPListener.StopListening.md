# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener).StopListening

## Method signature
```realbasic
 Sub StopListening()
```

## Remarks
Instructs the server to stop accepting TCP connections. Existing connections will continue to exist until they are explicitly closed. Pending connections will be dropped.