# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).ErrorName

## Method signature
```realbasic
 Protected Function ErrorName(ErrorNumber As Integer) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`ErrorNumber`|Integer|A libssh2 error number.|

## Return value
The name of the error number, if known. For example, `ErrorName(-31)="LIBSSH2_ERROR_SFTP_PROTOCOL"`.
