# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).AddUpload

## Method signature
```realbasic
 Sub AddUpload(Destination As SSH.SFTPStream, Source As BinaryStream)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Destination|[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|The network side of the transfer.|
|Source|BinaryStream|The local side of the transfer.|

## Remarks
Adds a new upload transfer to the queue.

## See also
* [SFTPTransferQueue.AddDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddDownload)
* [SFTPTransferQueue.RemoveTransfer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.RemoveTransfer)


