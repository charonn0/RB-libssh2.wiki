# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).Constructor

## Method Signature
```vbnet
 Sub Constructor(Session As SSH.SFTPSession, RemoteName As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession)|An SFTP session.|
|`RemoteName`|String|The path of the remote directory to list.|


## Remarks
Constructs a new instance of SFTPDirectory. The specified directory must exist.