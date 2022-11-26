# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener).ConnectionReceived

## Event signature
```realbasic
 Event Sub ConnectionReceived(Connection As SSH.TCPTunnel)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Connection`|[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel)|The newly received connection.|

## Remarks
Raised when a connection has been received.