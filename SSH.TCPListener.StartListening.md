# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener).StartListening

## Method signature
```realbasic
 Sub StartListening()
```

## Remarks
Instruct the SSH server to begin listening on its local network interface(s), identified by [RemoteInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemoteInterface), for inbound connections to [RemotePort](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemotePort). If `RemoteInterface=""` then the server will listen on _all_ of its local interfaces. If `RemotePort<=0` then the server will select a random ephemeral port to listen on, and the `RemotePort` property will be updated accordingly.

You must periodically call the [Poll()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Poll) method to poll the listener for activity. If a connection is received then the [ConnectionReceived()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.ConnectionReceived) event will be raised. If an error occurs then the [Error()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Error) event will be raised.

libssh2 will enqueue at most [MaxConnections](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.MaxConnections) before refusing to accept new ones. Once a connection is passed to the `ConnectionReceived()` event it is no longer counted against `MaxConnections`.
