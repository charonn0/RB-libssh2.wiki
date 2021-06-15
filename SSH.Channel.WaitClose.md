# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).WaitClose

## Method Signature
```vbnet
 Sub WaitClose()
```

## Remarks
This method enters a temporary blocking state until the remote host closes the channel or until an error occurs. If the server is still sending data then this method will return once the receive buffer is full and the [LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError) code will be `LIBSSH2_ERROR_CHANNEL_WINDOW_FULL`(-47), in which case you need to [Read()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read) from the channel before calling this method again.

This method is typically called after calling `Close()` in order to examine the exit status of the command or program being executed.

## See also
* [Channel.Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [Channel.ExitStatus](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ExitStatus)