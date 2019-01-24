# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).DisconnectReason

## Enum Declaration
```vbnet
Protected Enum DisconnectReason
  HostNotAllowed
  ProtocolError
  KeyExchangeFailed
  Reserved
  MACError
  CompressionError
  ServiceNotAvailable
  ProtocolVersionNotSupported
  HostKeyNotVerifiable
  ConnectionLost
  AppRequested
  TooManyConnections
  AuthCanceledByUser
  NoMoreAuthMethodsAvailable
  IllegalUsername
```

## Remarks
Used in the [Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session) class to indicate the reason for disconnecting.

## See also
* [Session.Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Close) method
* [Session.Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Close) event