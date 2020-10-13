# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).TryRead

## Method Signature
```vbnet
 Function TryRead(Count As Integer, StreamID As Integer, encoding As TextEncoding = Nil) as String
```

## Remarks
EXPERIMENTAL. Attempt to read from the channel without blocking.

## See also
* [Channel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)