# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).LastStatusCode

## Method Signature
```vbnet
 Function LastStatusCode() As Integer
```

## Return value
Returns the most recent SFTP status code. If `SFTPSession.LastError` or `SFTPStream.LastError` is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then the last status code is usually informative.