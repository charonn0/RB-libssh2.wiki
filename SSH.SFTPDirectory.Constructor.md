# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).Constructor

## Method Signature
```realbasic
 Protected Sub Constructor(Session As SSH.SFTPSession, RemoteName As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession)|An SFTP session.|
|`RemoteName`|String|The path of the remote directory to list.|


## Remarks
Constructs a new instance of SFTPDirectory. The specified directory must exist. 

This Constructor is only available to subclasses; in other places use one of these methods instead:

* [SFTPSession.ListDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.ListDirectory)
* [SFTPDirectory.Parent](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Parent)
* [SFTPDirectory.OpenSubdirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.OpenSubdirectory)
* [SFTPStream.Parent](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Parent)