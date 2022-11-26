# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).LastStatusCode

## Property declaration
```realbasic
 Dim LastStatusCode As Int32
```

## Return value
If [SFTPSession.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastError), [SFTPStream.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.LastError), or [SFTPDirectory.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.LastError) is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then the last status code will be one of the `LIBSSH2_FX_*` constants (e.g. `LIBSSH2_FX_PERMISSION_DENIED`.)

## See also
* [SFTPSession.LastStatusName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusName)