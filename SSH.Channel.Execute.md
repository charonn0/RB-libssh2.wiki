# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Execute

## Method Signatures
```realbasic
 Function Execute(Command As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Command`|String|A command line (without line endings).|


## Return value
Returns `True` if the command was executed. Check [Channel.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError) if this method returns `False`.

## Remarks
Execute a program on the server and attach its stdin, stdout, and stderr streams to this channel. This is equivalent to calling `ProcessStart("exec", Command)`.

## See also
* [Channel.ProcessStart](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ProcessStart)