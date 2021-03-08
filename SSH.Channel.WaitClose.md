# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).WaitClose

## Method Signature
```vbnet
 Sub WaitClose()
```

## Remarks
Enter a temporary blocking state until the remote host closes the channel, or until an error occurs. Typically called after calling `Close()` in order to examine the exit status. 

## See also
* [Channel.Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [Channel.ExitStatus](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ExitStatus)