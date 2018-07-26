# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).SSHStream

## Interface declaration
```vbnet
 Global Interface SSHStream
 Aggregates Readable, Writeable
```

## Remarks
This represents an I/O stream over SSH.

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Close)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Flush)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Read)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.ReadError)
* [ReadLine](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.ReadLine)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Write)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.WriteError)
* [WriteLine](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.WriteLine)

## Implemented by
* [Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel)
* [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)