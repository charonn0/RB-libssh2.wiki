# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream).LastError

## Property declaration
```vbnet
 Dim LastError As Integer
```
## Return value
Returns the most recent error code for the SFTPStream. 

If the error code is `LIBSSH2_ERROR_SFTP_PROTOCOL`(-31) then check [SFTPSession.LastStatusCode](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusCode) for details.