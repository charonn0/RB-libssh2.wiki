# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).IsDirectory

## Method Signature
```realbasic
 Function IsDirectory(Path As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Path`|String|The path to query.|

## Return value
Returns `True` if the `Path` exists and refers to a directory.

## See also
* [SFTPSession.ListDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.ListDirectory)