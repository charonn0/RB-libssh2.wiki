# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession).WorkingDirectory

## Property declaration
```vbnet
 Dim WorkingDirectory As String
```

## Remarks
Gets and sets the current working directory for the SFTP session. Paths that begin with a slash (`/`) are interpreted as absolute paths. Paths without a leading slash are interpreted as being relative to the current working directory.
