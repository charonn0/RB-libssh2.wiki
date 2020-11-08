# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener).ConnectionReceived

## Event signature
```vbnet
 Event Sub ConnectionReceived(Stream As SSH.TCPTunnel)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Stream`|[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel)|The newly received connection.|

## Remarks
Raised when a connection has been received.