# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).Connect

## Method Signatures
```vbnet
 Function Connect(Address As String, Port As Integer, TimeOut As UInt32 = 0) As Boolean
 Function Connect(Socket As TCPSocket, TimeOut As UInt32 = 0) As Boolean
```

## Parameters
### `Connect(String, Integer, UInt32)`
|Name|Type|Comment|
|----|----|-------|
|`Address`|String|The IP address or hostname to connect to.|
|`Port`|Integer|The port to connect to.|
|`TimeOut`|UInt32|Optional. The length of time to wait for the TCP socket to connect (in milliseconds).|

### `Connect(TCPSocket, UInt32)`
|Name|Type|Comment|
|----|----|-------|
|`Socket`|TCPSocket|The socket to use for establishing the session.|
|`TimeOut`|UInt32|Optional. The length of time to wait for the TCP socket to connect (in milliseconds).|

## Return value
Returns `True` if the SSH session was established.

## Remarks
Initiates an SSH session, either with the `Address` and `Port` parameters to open a new socket, or with the `Socket` parameter to use an existing connection. If you pass a `TCPSocket` that is not already connected then the `TCPSocket.Address` and `TCPSocket.Port` properties must be set to the address/port of the SSH server.

If the TCP socket doesn't connect within the `TimeOut` period then the attempt is aborted and [Session.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError) is set to `ERR_TIMEOUT_ELAPSED`(-509).

The default `TimeOut` is zero, which means no time out. The underlying TCP socket may still (eventually) time out, however, in which case `Session.LastError` will be the Xojo socket error code negated (e.g. -103 is a name resolution error.)

This method does not check the host's fingerprint or send the user's credentials.

## See also
* [Session.CheckHost](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.CheckHost)
* [Session.SendCredentials](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SendCredentials)
* [Session.IsConnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsConnected)
* [Session.IsAuthenticated](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsAuthenticated)