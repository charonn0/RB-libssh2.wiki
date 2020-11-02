# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).IsUpload

## Method signature
```vbnet
 Function IsUpload(Stream As SSH.SFTPStream) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Stream|[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|The network side of the transfer.|

## Return value
Returns `True` if the `Stream` represents an upload.

## See also
* [SFTPTransferQueue.AddUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddUpload)
