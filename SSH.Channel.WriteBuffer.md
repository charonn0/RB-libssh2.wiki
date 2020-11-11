# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).WriteBuffer

## Method Signatures
```vbnet
 Sub WriteBuffer(Data As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Data`|`MemoryBlock`|The data to write to the channel.|

## Remarks
This method is the same as [Write()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Write) except it takes a `MemoryBlock` instead of a `String`. This allows us to point to the `Data` directly instead of copying it.