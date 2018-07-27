# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).Get

## Method Signature
```vbnet
 Function Get(FileName As String) As SSH.SSHStream
 Function Get(FileName As String, WriteTo As Writeable) As Boolean
```

## Parameters
### `Get(String)`
|Name|Type|Comment|
|----|----|-------|
|`FileName`|String|The name of the file to download from the server.|

### `Get(String, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|`FileName`|String|The name of the file to download from the server.|
|`WriteTo`|Writeable|The stream to write downloaded data to.|

## Return value
### `Get(String)`
Returns an object that implements the [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream) interface, from which the downloaded data can be read.

### `Get(String, Writeable)`
Returns `True` if the file was downloaded successfully.

## Remarks
Downloads the file from the server using SFTP.