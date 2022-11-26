# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory).SuppressVirtualEntries

## Property declaration
```realbasic
 Dim SuppressVirtualEntries As Boolean = True
```

## Remarks
Gets and sets whether the directory listing will skip the current (`.`) and parent (`..`) virtual directory entries. Defaults to `True`.

If you wish to disable suppression you must set this property to `False` immediately after the object is created but before attempting to read or write any of its other properties.

## See also
* [SFTPDirectory.Parent](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Parent)
