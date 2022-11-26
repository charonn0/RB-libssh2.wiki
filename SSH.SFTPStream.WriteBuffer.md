# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream).WriteBuffer

## Method Signatures
```realbasic
 Sub WriteBuffer(Data As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Data`|`MemoryBlock`|The data to write to the SFTPStream.|

## Remarks
This method is the same as [Write()](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Write) except it takes a `MemoryBlock` instead of a `String`. This allows us to point to the `Data` directly instead of copying it.