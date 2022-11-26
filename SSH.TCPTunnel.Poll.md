# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).Poll

## Method Signature
```realbasic
 Function Poll(Timeout As Integer = 1000, EventMask As Integer = -1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Timeout`|Integer|Optional. If specified, the maximum period of time to wait for activity before returning, in milliseconds.|
|`EventMask`|Integer|Optional. If specified, a bitmask of `LIBSSH2_POLLFD_*` constants indicating which streams to poll. If not specified then all streams are polled.|

## Return value
Returns `True` if there was activity on the tunnel before the timeout elapsed.

## Remarks
Polls the tunnel for activity. If the tunnel is listening for an inbound connection then the listener is polled, in which case `EventMask` is ignored. If this method returns `True` then there was activity on the tunnel/listener. 

This method will raise the [Connected()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Connected), [DataAvailable()](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.DataAvailable), [Disconnected()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected), and [Error()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error) events as appropriate.

## See also
* [TCPTunnel.Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Read)
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)