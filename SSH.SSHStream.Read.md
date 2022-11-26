# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream).Read

## Method Signatures
```realbasic
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String Implements Readable.Read
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Count`|Integer|The number of bytes to read.|
|`Encoding`|`TextEncoding`|The TextEncoding of the data being read.|


## Return value
Returns a String containing the data that was read.

## Remarks
Reads bytes from a SSHStream if there is data available. 

## See also
* [SSHStream.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.EOF)