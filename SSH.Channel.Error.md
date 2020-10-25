# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Error

## Event signature
```vbnet
 Event Sub Error(Reasons As Integer)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Reasons`|Integer|A bitmask of one or more `LIBSSH2_POLLFD_*` constants.|

## Remarks
This event is raised if polling the channel resulted in an error condition. Check [Session.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError) for further details.

## See also
* [Channel.Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected)
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [Channel.PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)
