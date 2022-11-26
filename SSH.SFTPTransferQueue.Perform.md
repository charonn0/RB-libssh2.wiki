# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).Perform

## Method signature
```realbasic
 Sub Perform()
```

## Remarks
Triggers a `Timer` that calls [PerformOnce()](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.Perform) repeatedly until all transfers have completed.