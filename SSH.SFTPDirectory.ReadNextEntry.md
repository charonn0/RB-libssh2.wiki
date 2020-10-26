# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).ReadNextEntry

## Method Signature
```vbnet
 Function ReadNextEntry() As Boolean
```

## Return value
Returns `True` if there are still more entries to read.

## Remarks
This method reads the next directory entry and populates the [CurrentName](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentName), [CurrentLength](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentLength), etc. properties. Keep calling this method until it returns `False` to iterate over the entire directory. 