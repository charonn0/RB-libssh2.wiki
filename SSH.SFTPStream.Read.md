# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream).Read

## Method Signature
```realbasic
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Count`|Integer|The number of bytes to read.|
|`Encoding`|`TextEncoding`|The TextEncoding of the data being read.|


## Return value
Returns a String containing the data that was read.

## Remarks
Reads bytes from a SFTPStream if there is data available. 

## See also
* [SFTPStream.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.EOF)