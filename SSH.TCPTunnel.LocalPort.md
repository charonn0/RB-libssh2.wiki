# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).LocalPort

## Property declaration
```realbasic
 Dim LocalPort As Integer
```

## Remarks
The local port number that is initiating the outbound connection. If this property is not set to a custom value then a random ephemeral port is used, and this property is updated to reflect the chosen port. The local port number need not actually be available.

## See also
* [TCPTunnel.LocalInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.LocalInterface)