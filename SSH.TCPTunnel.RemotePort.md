# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).RemotePort

## Property declaration
```realbasic
 Dim RemotePort As Integer
```

## Remarks
When used with [Connect()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Connect), the port number on the third-party server we want the SSH server to open a connection to.

When used with [Listen()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Listen), the port on which the SSH server should accept connections. To have the server select a port for you set this to zero; after calling `Listen()` this property will be updated accordingly.

## See also
* [TCPTunnel.RemoteAddress](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.RemoteAddress)