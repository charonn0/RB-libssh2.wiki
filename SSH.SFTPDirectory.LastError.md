# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).LastError

## Property declaration
```realbasic
 Dim LastError As Int32
```

## Remarks
The most recent error code for the `SFTPDirectory`. This gets updated anytime a call into libssh2 returns an error code.

If the error code is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then check [SFTPSession.LastStatusCode](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusCode) for details.

## See also
* [List of error codes](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHException#error-numbers)