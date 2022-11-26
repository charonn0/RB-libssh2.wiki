# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Poll

## Method Signature
```realbasic
 Function Poll(Timeout As Integer = 1000, EventMask As Integer = -1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Timeout`|Integer|Optional. If specified, the maximum period of time to wait for activity before returning, in milliseconds.|
|`EventMask`|Integer|Optional. If specified, a bitmask of `LIBSSH2_POLLFD_*` constants indicating which streams to poll. If not specified then all streams are polled.|

## Return value
Returns `True` if there was activity on the channel before the timeout elapsed.

## Remarks
Polls the stream(s) indicated by the `EventMask`. If this method returns `True` then [Channel.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError) will contain a bitmask of `LIBSSH2_POLLFD_*` constants indicating which streams are ready. If it returns `False` because of an error condition then the `LastError` will contain the error code, otherwise (that is, no errors and no activity) the `LastError` will be zero.

This method will raise the [DataAvailable()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.DataAvailable), [Disconnected()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected), and [Error()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error) events (or combinations thereof) as appropriate.

## See also
* [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [Channel.PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)