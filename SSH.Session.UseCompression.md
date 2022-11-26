# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).UseCompression

## Property declaration
```realbasic
 Dim UseCompression As Boolean
```

## Remarks
Gets and sets whether the session will request compression. Defaults to True if compression is available on the client side. Changing this property's value has no effect once the session is connected.