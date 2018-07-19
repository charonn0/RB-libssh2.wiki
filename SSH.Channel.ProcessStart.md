# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).ProcessStart

## Method Signature
```vbnet
 Function ProcessStart(Request As String, Message As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Request`|String|The type of request (`shell`, `exec`, or `subsystem`).|
|`Message`|String|The request.|

## Return value
Returns `True` if the remote process was started.

## Remarks
Runs the requested command, executable, or subsystem.

## See also
* [Channel.Execute](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Execute)