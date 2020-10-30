# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).Comment ([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.AgentKey.Comment))

## Method Signature
```vbnet
 Function Comment(Index As Integer) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Index`|Integer|The index of the public key comment to get.|

## Remarks
Note: This method has been deprecated in favor of [AgentKey.Comment](https://github.com/charonn0/RB-libssh2/wiki/SSH.AgentKey.Comment).

Gets the comment associated with the key as `Index`.