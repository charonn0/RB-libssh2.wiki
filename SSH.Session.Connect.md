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
|`Socket`|TCPSocket|The socket to use for establishing the session.|

## Return value
Returns `True` if the SSH session was established.

## Remarks
Initiates an SSH session, either with the `Address` and `Port` parameters to open a new socket, or with the `Socket` parameter to use an existing connection.

This method does not check the host's fingerprint or send the user's credentials to the server.

## See also
* [Session.CheckHost](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.CheckHost)
* [Session.SendCredentials](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SendCredentials)
* [Session.IsConnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsConnected)
* [Session.IsAuthenticated](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsAuthenticated)