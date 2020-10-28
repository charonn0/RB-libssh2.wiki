# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).OpenFile

## Method Signature
```vbnet
 Function OpenFile(Optional FileName As String, TruePath As Boolean = False) As SSH.SFTPStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`FileName`|String|Optional. The name of the file in the directory to be downloaded. If not specified then the [CurrentName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentName) property is used.|
|`TruePath`|Boolean|Optional. If `True` and the `FileName` refers to a symlink, then target file is opened directly using its true path rather than the link's path.|

## Return value
An [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream) from which file data can be read, or `Nil` on error. Check [SFTPDirectory.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.LastError) if this method returns `Nil`.

## Remarks
Open a file in the directory for download.