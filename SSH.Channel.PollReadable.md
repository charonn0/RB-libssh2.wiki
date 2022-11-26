# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).PollReadable

## Method Signature
```realbasic
 Function PollReadable(Timeout As Integer = 1000, PollStdErr As Boolean = False) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Timeout`|Integer|Optional. The length of time to wait for activity, in milliseconds.|
|`PollStdErr`|Boolean|Optional. If `True` then the `stderr` stream is polled instead of `stdout`.|

## Return value
Returns True if data is available in the channel's read buffer. 

## Remarks
This method polls the channel for readability. The [DataAvailable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.DataAvailable), [Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected), and [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error) events will be raised if appropriate.


## See also
* [Channel.BytesReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable)
* [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Channel.PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)