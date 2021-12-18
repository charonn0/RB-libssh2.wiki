# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).Rename

## Method Signatures
```xojo
      Sub Rename(SourceName As String, DestinationName As String, Overwrite As Boolean = False)
 Function Rename(SourceName As String, DestinationName As String, Overwrite As Boolean = False) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`SourceName`|String|The path to the remote file to be renamed.|
|`DestinationName`|String|The new path for the file.|
|`Overwrite`|Boolean|Optional. If True, the destination file will be overwritten if it exists.|

## Return value
The version that returns a string will return the normalized `DestinationName` on success, and the normalized `SourceName` on error. 

## Remarks
Renames the specified file on the remote server using SFTP. Check [SFTPSession.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastError) to determine whether the rename operation succeeded.

## See also
* [SFTPDirectory.FullPath](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.FullPath)
* [SFTPDirectory.Name](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Name)
* [SFTPStream.FullPath](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.FullPath)
* [SFTPStream.Name](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Name)