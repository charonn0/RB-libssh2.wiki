# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).PerformOnce

## Method signature
```realbasic
 Function PerformOnce() As Boolean
```

## Return value
Returns `True` if there are still transfers in the queue. Call `PerformOnce()` again until it returns `False`.

## See also
* [SFTPTransferQueue.Perform](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.Perform)



