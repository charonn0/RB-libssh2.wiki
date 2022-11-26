# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).LocalInterface

## Property declaration
```realbasic
 Dim LocalInterface As NetworkInterface
```

## Remarks
Specifies the local `NetworkInterface` that is initiating the outbound connection. If this property is not set to a custom value then [Session.NetworkInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.NetworkInterface) is used. The `LocalInterface` need not refer to the same interface that the SSH session is using.

## See also
* [TCPTunnel.LocalPort](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.LocalPort)