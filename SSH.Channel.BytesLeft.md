# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).BytesLeft ([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RemoteBytesWriteable))

## Property declaration
```vbnet
 Dim BytesLeft As UInt32
```

## Remarks
Note: this property has been deprecated in favor of [`Channel.RemoteBytesWriteable`](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RemoteBytesWriteable).

Returns the number of bytes which the remote end may send without overflowing the window.
