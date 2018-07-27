# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).ListDirectory

## Method Signature
```vbnet
 Function ListDirectory(DirectoryName As String) As SSH.SSHStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`DirectoryName`|String|The name of the remote directory to list.|

## Return value
Returns an object that implements the SSHStream interface, from which the directory listing can be read.

## Remarks
Each call to SSHStream.Read on the returned object will read one filename.