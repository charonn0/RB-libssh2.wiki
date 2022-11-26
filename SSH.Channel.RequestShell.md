# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).RequestShell

## Method Signatures
```realbasic
 Sub RequestShell()
```

## Remarks
Requests that the user's default shell be started at the other end. Equivalent to `ProcessStart("shell", "")`.

## See also
* [Channel.ProcessStart](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ProcessStart)
* [Channel.RequestTerminal](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RequestTerminal)