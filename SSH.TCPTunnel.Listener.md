# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).Listener

## Property declaration
```realbasic
 Dim Listener As SSH.TCPListener
```

## Remarks
Returns a reference to the [TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener) that is actually doing the listening if the tunnel is in listen mode, or Nil if not.

## See also
* [TCPTunnel.IsListening](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.IsListening) property
* [TCPTunnel.Listen](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Listen) method