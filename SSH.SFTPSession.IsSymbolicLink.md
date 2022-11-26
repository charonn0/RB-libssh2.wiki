# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).IsSymbolicLink

## Method Signature
```realbasic
 Function IsSymbolicLink(Path As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Path`|String|The path of the file or directory to query.|

## Return value
Returns `True` if the `Path` is actually a symbolic link.

## See also
* [SFTPSession.CreateSymbolicLink](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.CreateSymbolicLink)
* [SFTPSession.ReadSymbolicLink](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.ReadSymbolicLink)