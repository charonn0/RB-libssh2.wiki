# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).PathExists

## Method Signature
```realbasic
 Function PathExists(Path As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Path`|String|The remote path to query.|


## Return value
Returns `True` if the specified `Path` exists on the server. Paths ending in `/` are interpreted as directories; some servers will fail the query if it's omitted.