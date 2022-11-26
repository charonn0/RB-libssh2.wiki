# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).LastError

## Property declaration
```realbasic
 Dim LastError As Int32
```

## Return value
Returns the most recent libssh2 error code for the SFTPSession. If this is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then [SFTPSession.LastStatusCode](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusCode) will contain the SFTP error code.

## See also
* [List of error codes](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHException#error-numbers)