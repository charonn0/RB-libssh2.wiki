# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Execute

## Method Signatures
```vbnet
 Function Execute(Command As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Command`|String|A command line.|


## Return value
Returns `True` if the command was executed.

## Remarks
Calls `ProcessStart("exec", Command)`. Use [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read) to read the output of the command (if any.)

## See also
* [Channel.ProcessStart](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ProcessStart)