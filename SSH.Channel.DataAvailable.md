# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).DataAvailable

## Event signature
```realbasic
 Event Sub DataAvailable(ExtendedStream As Boolean)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|`ExtendedStream`|Boolean|If `False` then the data is coming from `stdout`. If `True` then the data is coming from `stderr`.|

## Remarks
This event is raised by `Channel.PollReadable` if data can be read from the stream without blocking.

## See also
* [Channel.BytesReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable)
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)


