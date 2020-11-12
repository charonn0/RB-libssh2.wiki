# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel).EOF

## Method Signature
```vbnet
 Function EOF() As Boolean Implements Readable.EOF
```

## Return value
Returns `True` if the server has sent the SSH eof packet. If listening for an inbound connection this method will return `False` if we're still waiting and no errors have occurred.

## See also
* [Channel.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)