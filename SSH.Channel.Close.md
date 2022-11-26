# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).Close

## Method Signature
```realbasic
 Sub Close()
```

## Remarks
This method sends a message to the server indicating that no further data will be sent by the client. The server MAY continue to send data to the client until it sends its own "no further data" message.

## See also
* [Channel.WaitClose](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitClose)