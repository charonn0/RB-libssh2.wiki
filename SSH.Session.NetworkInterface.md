# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).NetworkInterface

## Property declaration
```realbasic
 Dim NetworkInterface As NetworkInterface
```

## Remarks
Gets and sets the local [NetworkInterface](http://docs.xojo.com/NetworkInterface) to be used. If left unspecified then the system will select one for you. Must be set before calling the [Connect()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Connect) method. If you pass a connected TCP socket to the `Connect()` method then this property is ignored.