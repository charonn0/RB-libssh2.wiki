# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).HasTransfer

## Method signatures
```realbasic
 Function HasTransfer(Stream As BinaryStream) As Boolean
 Function HasTransfer(Stream As SSH.SFTPStream) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Stream|`BinaryStream` or [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|One of the streams associated with the transfer.|

## Return value
Returns `True` if the `Stream` is in the queue.

## See also
* [SFTPTransferQueue.AddUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddUpload)
* [SFTPTransferQueue.AddDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddDownload)



