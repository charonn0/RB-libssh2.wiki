# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).AddDownload

## Method signature
```realbasic
 Sub AddDownload(Source As SSH.SFTPStream, Destination As BinaryStream)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Source|[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|The network side of the transfer.|
|Destination|BinaryStream|The local side of the transfer.|

## Remarks
Adds a new download transfer to the queue.

## See also
* [SFTPTransferQueue.AddUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddUpload)
* [SFTPTransferQueue.RemoveTransfer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.RemoveTransfer)


