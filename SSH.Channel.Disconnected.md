# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Disconnected

## Event signature
```realbasic
 Event Sub Disconnected()
```
## Remarks
This event is raised if polling the channel resulted in a disconnect condition. This may or may not be an error depending on the circumstances. Check [Channel.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError) and/or [Session.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError) if this occurs unexpectedly.

After receiving this event [Channel.IsOpen](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.IsOpen) will be `False` and [Channel.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF) will be `True`, however there may still be data to read in the internal buffer.

## See also
* [Channel.Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error)
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [Channel.PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)
