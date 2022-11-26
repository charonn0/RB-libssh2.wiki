# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[KnownHosts](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts).Constructor

## Method Signatures
```realbasic
 Sub Constructor(Session As SSH.Session)
 Sub Constructor(Session As SSH.Session, KnownHostsFile As FolderItem)
```

## Parameters
### `Constructor(SSH.Session)`
|Name|Type|Comment|
|----|----|-------|
|`Session`|SSH.Session|An SSH session.|

### `Constructor(SSH.Session, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|`Session`|SSH.Session|An SSH session.|
|`KnownHostsFile`|FolderItem|A file to read known hosts from.|


## Remarks
Constructs a new instance of KnownHosts, optionally loading the specified known hosts file.