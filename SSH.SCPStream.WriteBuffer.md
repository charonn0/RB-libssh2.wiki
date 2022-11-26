# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SCPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream).WriteBuffer

## Method Signatures
```realbasic
 Sub WriteBuffer(Data As MemoryBlock, StreamID As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Data`|`MemoryBlock`|The data to write to the channel.|
|`StreamID`|Integer|The stream to write to.|

## Remarks
This method is the same as [Write()](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Write) except it takes a `MemoryBlock` instead of a `String`. This allows us to point to the `Data` directly instead of copying it.