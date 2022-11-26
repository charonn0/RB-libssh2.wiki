# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).BlockInbound

## Method Signature
```realbasic
 Function BlockInbound() As Boolean
```

## Return value
Returns True if reading from the the session (via Channel, SFTPStream, etc.) would block.
