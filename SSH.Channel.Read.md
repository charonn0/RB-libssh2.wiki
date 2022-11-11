# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Read

## Method Signatures
```xojo
 Function Read(Count As Integer, StreamID As Integer, encoding As TextEncoding = Nil) As String
 Private Function Read(Count As Integer, encoding As TextEncoding = Nil) As String Implements Readable.Read
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Count`|Integer|The number of bytes to read.|
|`StreamID`|Integer|The stream to read from.|
|`Encoding`|`TextEncoding`|Optional. The TextEncoding of the data being read.|


## Return value
Returns a String containing the data that was read. When called on the `Readable` (or [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream)) interface `StreamID=0` will be used.

## Remarks
Reads bytes from a channel if there is data available. 

## See also
* [Channel.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)