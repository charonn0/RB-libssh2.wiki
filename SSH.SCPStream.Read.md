# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SCPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream).Read

## Method Signatures
```realbasic
 Function Read(Count As Integer, StreamID As Integer, encoding As TextEncoding = Nil) As String
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Count`|Integer|The number of bytes to read.|
|`StreamID`|Integer|Optional/Ignored. Exists because the overridden superclass method has it.|
|`Encoding`|`TextEncoding`|Optional. The TextEncoding of the data being read.|

## Return value
Returns a String containing the data that was read. If the number of bytes read exceeds the purported Length of the file then the extra bytes will be truncated.

## See also
* [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
* [SCPStream.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.EOF)