# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).LastError

## Property declaration
```vbnet
 Dim LastError As Int32
```

## Return value
The most recent error code for the Agent instance.


## Remarks
This gets updated anytime a call into libssh2 returns an error code.