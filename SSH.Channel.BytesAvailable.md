# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).BytesAvailable ([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable))

## Property declaration
```vbnet
 Dim BytesAvailable As UInt32
```

## Remarks
Note: this property has been deprecated in favor of [`Channel.BytesReadable`](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable).

Returns the number of bytes actually available to be read.

## See also
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)