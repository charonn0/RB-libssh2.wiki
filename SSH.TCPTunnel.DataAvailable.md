# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).DataAvailable

## Event signature
```realbasic
 Event Sub DataAvailable()
```

## Remarks
This event is raised by [TCPTunnel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Poll) or [TCPTunnel.PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable) if data can be read from the tunnel without blocking.

## See also
* [TCPTunnel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Read)


