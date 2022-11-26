# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Flush

## Method Signatures
```realbasic
 Sub Flush(StreamID As Integer)
 Private Sub Flush() Implements Writeable.Flush
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`StreamID`|Integer|The stream number to flush.|

## Remarks
Flushes the specified stream. The default/main stream is stream `0`.

## See also
* [Channel.Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Write)