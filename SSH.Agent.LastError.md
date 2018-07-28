# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).LastError

## Method Signature
```vbnet
 Function LastError() As Integer
```

## Return value
The most recent error code for the Agent instance.


## Remarks
This gets updated anytime a call into libssh2 returns an error code.