# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).X11Open

## Event Signature
```vbnet
 Event Sub X11Open(Channel As SSH.Channel, Host As String, Port As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Channel|[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel)|The channel that hosts the X11 tunnel.|
|Host|String|The address of the X11 server.|
|Port|Port|The port of the x11 server.|

## Remarks
Raised when a X11 connection has been accepted.