# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Read

## Method Signatures
```realbasic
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
Reads bytes from a stream within the channel if there is data available. 

A channel has at least one and possibly several (up to 2<sup>32</sup>) independent streams, identified by their stream ID. For example, if the channel represents the I/O streams of a program executing on the server then stream ID `0` represents StdIn and StdOut, while ID `1` represents StdErr.

## See also
* [Channel.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)