# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).RemoveTransfer

## Method signatures
```realbasic
 Sub RemoveTransfer(Stream As BinaryStream)
 Sub RemoveTransfer(Stream As SSH.SFTPStream)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Stream|`BinaryStream` or [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|One of the streams associated with the transfer.|

## Remarks
Removes the transfer from the queue.

## See also
* [SFTPTransferQueue.AddUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddUpload)
* [SFTPTransferQueue.AddDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddDownload)


