# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).GetLastError

## Method Signature
```realbasic
 Function GetLastError() As Integer
```

## Return value
Returns the most recent internal error code for the session. 

## Remarks
Most operations return an error code that is stored in the [LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError) property. Other operations return other sorts of data,
and you must call this method to receive the error code.

## See also
* [List of error codes](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHException#error-numbers)