# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SCPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream).EOF

## Method Signature
```realbasic
 Function EOF() As Boolean Implements Readable.EOF
```
## Return value
Returns `True` if the server has sent the SSH eof packet **or** if the current [Position](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Position) is equal to the total [Length](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Length).

## See also
* [Channel.EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)