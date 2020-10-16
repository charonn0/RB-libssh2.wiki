# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream).Constructor

## Method Signatures
```vbnet
 Protected Sub Constructor(Session As SSH.SFTPSession, RemoteName As String, Flags As Integer, Mode As Integer, Directory As Boolean = False)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|SSH.SFTPSession|An SFTP session.|
|`RemoteName`|String|The remote file to work on.|
|`Flags`|Integer|Indicates what sort of operation will be done.|
|`Mode`|Integer|The Unix-style permissions of the remote file.|
|`Directory`|Boolean|Whether the `RemoteName` refers to a directory.|

## Remarks
Constructs a new instance of SFTPStream. This class cannot be instantiated directly from outside the `SSH` module. Use the `Get`, `Put`, or `ListDirectory` methods of the [SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession) class to create instances of this class.