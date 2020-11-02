# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).IsDownload

## Method signature
```vbnet
 Function IsDownload(Stream As SSH.SFTPStream) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Stream|[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|The network side of the transfer.|

## Return value
Returns `True` if the `Stream` represents a download.

## See also
* [SFTPTransferQueue.AddDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddDownload)


