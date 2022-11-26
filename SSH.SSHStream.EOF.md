# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream).EOF

## Method Signature
```realbasic
 Function EOF() As Boolean Implements Readable.EOF
```

## Return value
Returns `True` if the EOF has been signalled.

## Remarks
When reading from the SSHStream this method will return the EOF status.