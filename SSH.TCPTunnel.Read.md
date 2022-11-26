# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).Read

## Method signature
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
Reads bytes from a tunnel if there is data available. 

## See also
* [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)