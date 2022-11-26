# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).IsDownload

## Method signatures
```realbasic
 Function IsDownload(Stream As BinaryStream) As Boolean
 Function IsDownload(Stream As SSH.SFTPStream) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Stream|`BinaryStream` or [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|One of the streams associated with the transfer.|


## Return value
Returns `True` if the transfer that the `Stream` is associated with is a download.

## See also
* [SFTPTransferQueue.AddDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddDownload)


