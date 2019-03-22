# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).IgnoreMessage

## Event Signature
```vbnet
 Event Sub IgnoreMessage(Message As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Message|String|The ignorable message.|

## Remarks
Raised when a SSH_MSG_IGNORE message is received on the session. These messages are sent to obfuscate the volume/rate of data actually being sent.

