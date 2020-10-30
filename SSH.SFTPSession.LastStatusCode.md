# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).LastStatusCode

## Property declaration
```vbnet
 Dim LastStatusCode As Int32
```

## Return value
Returns the most recent SFTP status code. If `SFTPSession.LastError` or `SFTPStream.LastError` is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then the last status code is usually informative.

## See also
* [SFTPSession.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastError)
* [SFTPSession.LastStatusName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusName)