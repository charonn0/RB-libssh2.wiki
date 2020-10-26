# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).LastError

## Method Signature
```vbnet
 Function LastError() As Int32
```

## Return value
The most recent error code for the `SFTPDirectory`.


## Remarks
This gets updated anytime a call into libssh2 returns an error code.