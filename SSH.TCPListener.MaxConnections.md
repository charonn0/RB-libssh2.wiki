# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener).MaxConnections

## Property declaration
```realbasic
 Dim MaxConnections As Integer
```

## Remarks
This value is the maximum number of pending connections that the server will enqueue before rejecting further attempts. A "pending connection" is one that has been received by the server but not yet accepted by the client (your app). Call the [Poll()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Poll) method to accept pending connections and raise the [ConnectionReceived()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.ConnectionReceived) event. Once a connection is passed to `ConnectionReceived()` it is no longer counted against `MaxConnections`.

This value cannot be changed while listening.