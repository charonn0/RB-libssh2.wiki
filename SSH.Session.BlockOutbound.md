# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).BlockOutbound

## Method Signature
```realbasic
 Function BlockOutbound() As Boolean
```

## Return value
Returns True if writing to the the session (via Channel, SFTPStream, etc.) would block.