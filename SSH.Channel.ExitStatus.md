# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).ExitStatus

## Property declaration
```realbasic
 Dim ExitStatus As Integer
```

## Remarks
Gets the exit status of the program executed on the server by the [ProcessStart](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ProcessStart) method. Note that the exit status may not be available if the remote end has not yet set its status to closed. Call `Close()` to set the *local* status to closed, and then `WaitClose()` to wait for the server to change its status too.


## See also
* [Channel.Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [Channel.WaitClose](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitClose)