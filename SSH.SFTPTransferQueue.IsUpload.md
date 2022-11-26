# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).IsUpload

## Method signatures
```realbasic
Function IsUpload(Stream As BinaryStream) As Boolean 
Function IsUpload(Stream As SSH.SFTPStream) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Stream|`BinaryStream` or [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)|One of the streams associated with the transfer.|

## Return value
Returns `True` if the transfer that the `Stream` is associated with is an upload.

## See also
* [SFTPTransferQueue.AddUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddUpload)
