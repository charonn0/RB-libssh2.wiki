# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).Count

## Method Signature
```realbasic
 Function Count() As Integer
```

## Remarks
Returns the number of keys known to the agent. Call [Agent.Refresh](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Refresh) at least once before calling this method.