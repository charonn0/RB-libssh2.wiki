# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).Connect

## Method signature
```realbasic
 Function Connect() As Boolean
```

## Remarks
Initiates an outbound TCP connection via the SSH server to the third-party server specified by the [RemoteAddress](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.RemoteAddress) and [RemotePort](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.RemotePort) properties. If the connection was successful the [Connected](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Connected) event will be raised and this method returns `True`. Otherwise, the [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Error) event will be raised. 

Once connected you may read and write to the tunnel like any other `Channel`.

## See also
* [TCPTunnel.Listen](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Listen)


