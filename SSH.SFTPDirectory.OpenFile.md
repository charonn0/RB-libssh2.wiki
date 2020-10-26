# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).OpenFile

## Method Signature
```vbnet
 Function OpenFile(Optional FileName As String) As SSH.SFTPStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`FileName`|String|Optional. The name of the file to be downloaded. If not specified then the [CurrentName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentName) property is used.|

## Return value
If [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream) from which file data can be read.

## Remarks
Open a file in the directory for download.