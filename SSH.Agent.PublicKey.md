# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent).PublicKey ([Deprecated](https://github.com/charonn0/RB-libssh2/wiki/SSH.AgentKey.PublicKey))

## Method Signature
```vbnet
 Function PublicKey(Index As Integer) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Index`|Integer|The index of the public key to get.|

## Remarks
Note: This method has been deprecated in favor of [AgentKey.PublicKey](https://github.com/charonn0/RB-libssh2/wiki/SSH.AgentKey.PublicKey).

Gets the public key at `Index`.