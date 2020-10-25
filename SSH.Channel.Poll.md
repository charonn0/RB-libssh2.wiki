# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Poll

## Method Signature
```vbnet
 Function Poll() As Boolean
```

## Remarks
Polls all streams. If this method returns `True` then [Channel.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError) will contain a bitmask of `LIBSSH2_POLLFD_*` constants indicating which streams are ready. 

## See also
* [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
* [Channel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [Channel.PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)