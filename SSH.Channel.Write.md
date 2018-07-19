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
Writes to the channel.
