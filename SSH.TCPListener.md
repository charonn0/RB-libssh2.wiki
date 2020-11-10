# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).TCPListener

## Class Declaration
```vbnet
 Protected Class TCPListener
```

## Remarks
This class instructs the SSH server to begin listening for inbound TCP connections of the [RemoteInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemoteInterface) and [RemotePort](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemotePort). If `RemoteInterface` is the empty string then the server will listen on all of its interfaces. If `RemotePort` is zero then the server will select a random port which you can determine by reading the `RemotePort` after [StartListening](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.StartListening) finishes successfully.

## Event definitions
* [ConnectionReceived](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.ConnectionReceived)
* [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Error)

## Methods
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Constructor)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Poll)
* [StartListening](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.StartListening)
* [StopListening](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.StopListening)

## Properties
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Handle)
* [IsListening As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.IsListening)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.LastError)
* [MaxConnections As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.MaxConnections)
* [RemoteInterface As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemoteInterface)
* [RemotePort As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemotePort)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Session)

## See also
* [TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel) class