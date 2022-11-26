# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Open

## Method Signature
```realbasic
 Shared Function Open(Session As SSH.Session, Type As String, WindowSize As UInt32, PacketSize As UInt32, Message As String) As SSH.Channel
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session)|An active SSH session to use.|
|`Type`|String|The request type.|
|`WindowSize`|UInt32|The maximum amount of unacknowledged data remote host is allowed to send before receiving an `SSH_MSG_CHANNEL_WINDOW_ADJUST` packet.|
|`PacketSize`|UInt32|The maximum number of bytes remote host is allowed to send in a single packet.|
|`Message`|String|Additional data as required by the selected channel Type.|

## Return value
Returns an instance of `Channel`, or `Nil` on error. Check [Session.GetLastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetLastError) (_not_ `Session.LastError`) for error details.

## Remarks
Creates a new channel over the session.

## See also
* [SSH.OpenChannel](https://github.com/charonn0/RB-libssh2/wiki/SSH.OpenChannel)
