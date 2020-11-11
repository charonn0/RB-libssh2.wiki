# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SSHException

## Class Declaration
```vbnet
 Protected Class SSHException
 Inherits RuntimeException
```

## Remarks
This exception type is raised whenever the binding detects that an error has occurred. The `ErrorNumber` and `Message` properties will usually provide information about what the error was.

### Error numbers
The `ErrorNumber` property may contain an error number from one of three sources: libssh2 itself, the binding, or the Xojo TCPSocket. For consistency with libssh2's error numbers, all error numbers from the binding _and_ the TCPSocket are negative numbers; binding errors by design, TCPSocket errors by negation of the actual socket error number (so error `102` becomes `-102`, etc).

|Range|Source|
|----|----|
|-1 to -99|libssh2|
|-100 to -199|Xojo TCPSocket|
|-500 to -599|This binding|









