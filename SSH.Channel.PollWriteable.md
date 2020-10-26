# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).PollWriteable

## Method Signature
```vbnet
 Function PollWriteable(Timeout As Integer = 1000) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Timeout`|Integer|Optional. The length of time to wait for activity, in milliseconds.|

## Remarks
Returns True if data can be written to the stream without blocking.

## See also
* [Channel.BytesWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesWriteable)
* [Channel.Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Write)
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [SSH.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Poll)