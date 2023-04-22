# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[KnownHosts](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts).Load

## Method Signatures
```realbasic
 Function Load(KnownHostsFile As FolderItem) As Integer
 Function Load(KnownHostLines As String) As Boolean
```

## Parameters
### `Load(FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|`KnownHostsFile`|FolderItem|A file containing known host lines.|

### `Load(String)`
|Name|Type|Comment|
|----|----|-------|
|`KnownHostsLines`|String|A string containing known host lines.|


## Return value
Returns the number of hosts that were successfully loaded. 

## Remarks
Loads one or more known host lines from a file or from memory. 

## See also
* [KnownHosts.Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Constructor)