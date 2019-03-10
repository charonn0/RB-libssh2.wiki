# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SSHStream

## Interface declaration
```vbnet
 Global Interface SSHStream
 Aggregates Readable, Writeable
```

## Remarks
This represents an I/O stream over SSH. If the stream represents the input/output stream of a program then only the StdIn and StdOut streams are accessible. 

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Close)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Flush)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Read)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.ReadError)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Write)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.WriteError)

## Implemented by
* [Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel)
* [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)