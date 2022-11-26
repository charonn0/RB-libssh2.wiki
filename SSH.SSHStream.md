# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SSHStream

## Interface declaration
```realbasic
 Global Interface SSHStream
 Aggregates Readable, Writeable
```

## Remarks
This represents a binary data stream over SSH. If the stream is the input/output of a program then only the StdIn and StdOut streams are accessible. 

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Close)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Flush)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Read)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.ReadError)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Write)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.WriteError)

## (Pseudo) Properties
* [Length As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Length)
* [Position As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream.Position)

## Implemented by
* [Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel)
* [SCPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream)
* [SFTPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream)