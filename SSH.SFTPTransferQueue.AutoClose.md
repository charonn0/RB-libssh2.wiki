# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).AutoClose

## Property declaration
```realbasic
 Dim AutoClose As Boolean
```

## Remarks
If `True` (the default) then both the remote SFTPStream and the local BinaryStream will have their `Close()` methods called automatically. If `False`
then you must be sure to close the streams yourself at some point, typically in the [TransferComplete()](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.TransferComplete) event.
