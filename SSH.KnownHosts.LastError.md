# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[KnownHosts](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts).LastError

## Property declaration
```realbasic
 Dim LastError As Int32
```

## Return value
The most recent error code for the KnownHosts instance.


## Remarks
This gets updated anytime a call into libssh2 returns an error code.

## See also
* [List of error codes](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHException#error-numbers)