# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SCPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream).Write

## Method Signatures
```realbasic
 Sub Write(text As String, StreamID As Integer)
 Sub Write(text As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Text`|String|The data to write to the Channel.|
|`StreamID`|Integer|Optional/Ignored. Exists because the overridden superclass method has it.|

## Remarks
Write (upload) to the stream. If writing the `Text` would cause the [Position](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Position) to exceed the [Length](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Length) then an exception will be raised.
