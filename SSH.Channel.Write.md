# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Write

## Method Signatures
```vbnet
 Sub Write(text As String, StreamID As Integer)
 Private Sub Write(text As String) Implements Writeable.Write
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Text`|String|The data to write to the Channel.|
|`StreamID`|Integer|The stream to write to.|

## Remarks
Writes to the channel. When called on the `Writeable` (or [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream)) interface `StreamID=0` will be used.
