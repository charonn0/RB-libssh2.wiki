# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).CreateTunnel([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel))

## Method Signature
```vbnet
 Shared Function CreateTunnel(Session As SSH.Session, RemoteHost As String, RemotePort As Integer, LocalHost As String, LocalPort As Integer) as SSH.Channel
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session)|An active SSH session to use.|
|`RemoteHost`|String|The address of the third party.|
|`RemotePort`|Integer|The port number on the third party.|
|`LocalHost`|String|The interface to tunnel connections through.|
|`RemotePort`|Integer|The port number on the interface.|

## Return value
Returns an instance of `Channel` representing the tunnel, or `Nil` on error.

## Remarks
This method has been deprecated in favor of the [TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel) class.

Creates a new channel over the Session which tunnels a TCP/IP connection via the remote host to a third party. Communication from the client to the SSH server remains encrypted, communication from the server to the 3rd party host travels in cleartext.
  