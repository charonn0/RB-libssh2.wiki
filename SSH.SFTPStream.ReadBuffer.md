# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream).ReadBuffer

## Method Signature
```realbasic
 Function ReadBuffer(Count As Integer) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Count`|Integer|The number of bytes to read.|

## Return value
Returns a MemoryBlock containing the data that was read.

## Remarks
This method is the same as [Read()](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Read) except it returns a MemoryBlock instead of a String. 

## See also
* [SFTPStream.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.EOF)