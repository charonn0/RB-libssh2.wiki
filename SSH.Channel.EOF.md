# [libssh2](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).EOF

## Method Signatures
```vbnet
 Function EOF() As Boolean
 Sub EOF(Assigns b As Boolean)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`b`|Boolean|Whether the EOF has been reached|


## Return value
Returns `True` if the EOF has been signalled.

## Remarks
When reading from the Channel this method will return the EOF status. When writing to the Channel this method sets the EOF.

