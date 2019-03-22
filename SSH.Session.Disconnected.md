# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).Disconnected

## Event Signature
```vbnet
 Event Sub Disconnected(Reason As SSH.DisconnectReason, Message As String, Language As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Reason|[DisconnectReason](https://github.com/charonn0/RB-libssh2/wiki/SSH.DisconnectReason)|The reason for ending the session.|
|Message|String|The optional message sent with the disconnect command, if any.|
|Language|String|The language of the message.|

## Remarks
Raised when a the SSH session has disconnected.

## See also
* [Session.Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Close)