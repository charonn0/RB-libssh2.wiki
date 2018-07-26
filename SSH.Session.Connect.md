# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).Connect

## Method Signature
```vbnet
 Function Connect(Address As String, Port As Integer) As Boolean
 Function Connect(Socket As TCPSocket) As Boolean
```

## Parameters
### `Connect(String, Integer)`
|Name|Type|Comment|
|----|----|-------|
|`Address`|String|The IP address or hostname to connect to.|
|`Port`|Integer|The port to connect to.|

### `Connect(TCPSocket)`
|Name|Type|Comment|
|----|----|-------|
|`Socket`|TCPSocket|The socket to use for establishing the connection.|

## Return value
Returns `True` if the SSH session was established.

## Remarks
Opens a TCP connection to the specified address and begins an SSH session over it.
