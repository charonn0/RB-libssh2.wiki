# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).ReadNextEntry

## Method Signature
```realbasic
 Function ReadNextEntry() As Boolean
```

## Return value
Returns `True` if the next entry was read. Returns `False` on error or if there are no further entries.

## Remarks
This method reads the next directory entry and populates the [CurrentName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentName), [CurrentLength](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentLength), etc. properties. Keep calling this method until it returns `False` to iterate over the entire directory. 