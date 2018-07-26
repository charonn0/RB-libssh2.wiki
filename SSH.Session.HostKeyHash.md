# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).HostKeyHash

## Method Signature
```vbnet
 Function HostKeyHash(Type As SSH.HashType) As MemoryBlock
```

## Parameters
### `HostKeyHash(HashType)`
|Name|Type|Comment|
|----|----|-------|
|`Type`|[HashType](https://github.com/charonn0/RB-libssh2/wiki/SSH.HashType)|The type of hash to generate.|

## Return value
Returns the hash value of the host's key.
