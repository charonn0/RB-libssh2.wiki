# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).ListDirectory

## Method Signature
```realbasic
 Function ListDirectory(DirectoryName As String) As SSH.SFTPDirectory
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`DirectoryName`|String|The path of the remote directory to list.|

## Return value
Returns an [SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory) representing the remote directory, or `Nil` on error. Check [SFTPSession.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastError) for error details.

