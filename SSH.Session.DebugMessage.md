# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).DebugMessage

## Event Signature
```vbnet
 Event Sub DebugMessage(AlwaysDisplay As Boolean, Message As String, Language As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|AlwaysDisplay|Boolean|Whether the message should be displayed.|
|Message|String|The debug message.|
|Language|String|The language of the message.|

## Remarks
Raised when a debug message is emitted.

## See also
* [Session.Verbose](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Verbose)