# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).TransferComplete

## Event signature
```realbasic
 Event Sub TransferComplete(NetworkStream As SSH.SFTPStream, FileStream As BinaryStream)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|NetworkStream|[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|The network side of the transfer.|
|FileStream|BinaryStream|The local side of the transfer.|

## Remarks
This event is raised when a transfer completes, successfully or not. You can use the [IsDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.IsDownload) and [IsUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.IsUpload) methods to determine what kind of transfer the `NetworkStream` represents.

## See also
* [SFTPTransferQueue.AutoClose](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AutoClose)


