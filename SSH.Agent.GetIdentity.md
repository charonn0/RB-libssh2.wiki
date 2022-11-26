# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).GetIdentity

## Method Signature
```realbasic
 Function GetIdentity(Index As Integer) As SSH.AgentKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Index`|Integer|The index of the identity to get.|

## Return value
An instance of [AgentKey](https://github.com/charonn0/RB-libssh2/wiki/SSH.AgentKey) representing the identity at `Index` in the agent's list.