# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).MakeDirectory

## Method Signature
```realbasic
 Sub MakeDirectory(DirectoryName As String, Mode As Integer = &o744)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`DirectoryName`|String|The name of the remote directory to create.|
|`Mode`|Integer|Optional. The Unix-style permissions to apply to the directory.|

## Remarks
Creates the specified directory on the remote server using SFTP.