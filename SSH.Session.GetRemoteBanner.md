# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).GetRemoteBanner

## Method Signature
```realbasic
 Function GetRemoteBanner() As String
```

## Return value
Returns the server's welcome banner, if any.

## Remarks
After [Connect()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Connect) returns successfully, you may call this method to read the server's welcome banner, if it has one.
