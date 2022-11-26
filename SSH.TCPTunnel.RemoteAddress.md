# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).RemoteAddress

## Property declaration
```realbasic
 Dim RemoteAddress As String
```

## Remarks
When used with [Connect()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Connect), the hostname or IP address of the third-party server we want the SSH server to open a connection to. If a hostname is provided then the SSH server will resolve it to an IP address according to its own DNS configuration.

When used with [Listen()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Listen), the IP address of the network interface the SSH server should listen on. If this property is the empty string then the SSH server will listen on all of its interfaces.

## See also
* [TCPTunnel.RemotePort](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.RemotePort)