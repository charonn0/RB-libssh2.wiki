# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).LastError

## Property declaration
```vbnet
 Dim LastError As Int32
```

## Return value
Returns the most recent libssh2 error code for the SFTPSession. Not to be confused with the last SFTP status code.

## See also
* [SFTPSession.LastStatusCode](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusCode)
* [SFTPSession.LastStatusName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusName)