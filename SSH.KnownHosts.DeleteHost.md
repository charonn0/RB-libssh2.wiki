# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[KnownHosts](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts).DeleteHost

## Method Signatures
```realbasic
 Sub DeleteHost(ActiveSession As SSH.Session)
 Sub DeleteHost(Index As Integer)
```

## Parameters
### `DeleteHost(SSH.Session)`
|Name|Type|Comment|
|----|----|-------|
|`Session`|SSH.Session|An SSH session whose host+key should be removed from the list.|

### `DeleteHost(Integer)`
|Name|Type|Comment|
|----|----|-------|
|`Index`|Integer|The index of the host+key to delete from the list.|


## Remarks
Deletes a host from the list.