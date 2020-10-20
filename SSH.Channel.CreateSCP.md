# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).CreateSCP ([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor))

## Method Signature
```vbnet
 Shared Function CreateSCP(Session As SSH.Session, Path As String, Mode As Integer, Length As UInt32, ModTime As Integer, AccessTime As Integer) As SSH.Channel
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session)|An active SSH session to use.|
|`Path`|String|The full remote path to save the upload to.|
|`Mode`|Integer|The Unix-style permissions of the remote file.|
|`Length`|Integer|The total size in bytes of the file being uploaded.|
|`ModTime`|Integer|The last modified time of the file, or zero.|
|`AccessTime`|Integer|The last accessed time of the file, or zero.|


## Return value
Returns an instance of `Channel` to which uploaded can be written.

## Remarks
This method has been deprecated in favor of [SCPStream.Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor).

Creates a new channel over the session for uploading over SCP. Perform the upload by writing to the returned Channel object. Make sure to call [Channel.Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close) when finished. 

## See also
* [SSH.Put](https://github.com/charonn0/RB-libssh2/wiki/SSH.Put)
