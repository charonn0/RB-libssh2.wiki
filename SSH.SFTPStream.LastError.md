# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream).LastError

## Property declaration
```realbasic
 Dim LastError As Int32
```
## Return value
Returns the most recent error code for the SFTPStream. 

If the error code is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then check [SFTPSession.LastStatusCode](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusCode) for details.

## See also
* [SFTPStream.LastErrorName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.LastErrorName)
* [List of error codes](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHException#error-numbers)