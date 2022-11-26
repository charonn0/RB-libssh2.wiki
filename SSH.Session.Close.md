# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).Close

## Method Signature
```realbasic
 Sub Close(Description As String = "The session has ended.", Reason As SSH.DisconnectReason = SSH.DisconnectReason.AppRequested, Language As String = "")
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Description`|String|Optional. A human-readable description for why the session is being closed.|
|`Reason`|[DisconnectReason](https://github.com/charonn0/RB-libssh2/wiki/SSH.DisconnectReason)|Optional. The reason for ending the session.|
|`Language`|String|Optional. The language code of the `Description`.|

## Remarks
Ends the SSH session and closes the socket.
