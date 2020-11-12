# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).EOF

## Method Signature
```vbnet
 Function EOF() As Boolean Implements Readable.EOF
```

## Return value
Returns `True` if the server has sent the SSH eof packet. If listening for an inbound connection this method will return `False` if we're still waiting and no errors have occurred.

TCP does not have an equivalent to an eof packet. Consequently this method will not return `True` so long as the connection remains open, even if no further data will actually be received.

## See also
* [Channel.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)