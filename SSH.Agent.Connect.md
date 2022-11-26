# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).Connect

## Method Signature
```realbasic
 Function Connect() As Boolean
```

## Return value
Returns `True` if the connection was established. Check [Agent.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.LastError) for details if this method returns `False`.

## Remarks
Attempts to connect to the SSH agent.