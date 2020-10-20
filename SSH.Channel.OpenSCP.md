# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).OpenSCP ([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor))

## Method Signature
```vbnet
 Shared Function OpenSCP(Session As SSH.Session, Path As String) As SSH.Channel
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Session`|[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session)|An active SSH session to use.|
|`Path`|String|The full remote path of the file being downloaded.|

## Return value
Returns an instance of `Channel` from which the download can be read.

## Remarks
This method has been deprecated in favor of [SCPStream.Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor).

Creates a new channel over the session for downloading over SCP. Perform the download by reading from the returned Channel object until Channel.EOF returns True.

## See also
* [SSH.Get](https://github.com/charonn0/RB-libssh2/wiki/SSH.Get)
