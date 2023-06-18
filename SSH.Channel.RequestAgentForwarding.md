# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).RequestAgentForwarding

## Method Signatures
```realbasic
 Sub RequestAgentForwarding(ActiveAgent As SSH.Agent)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`ActiveAgent`|[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent)|The instance of `Agent` to use.|

## Remarks
Requests that the local agent service be forward over SSH for use by the server. Note that this does not make sense for all channel types and may be ignored by the server despite returning success.