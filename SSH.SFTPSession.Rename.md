# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).Rename

## Method Signature
```vbnet
 Sub Rename(SourceName As String, DestinationName As String, Overwrite As Boolean = False)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`SourceName`|String|The name of the remote file to be renamed.|
|`DestinationName`|String|The new name for the file.|
|`Overwrite`|Boolean|Optional. If True, existing files of the same name will be overwritten.|

## Remarks
Renames the specified file on the remote server using SFTP.