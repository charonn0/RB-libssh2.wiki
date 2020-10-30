# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SCPStream

## Class Declaration
```vbnet
 Protected Class SCPStream
 Inherits Channel
 Implements SSHStream
```

## Remarks
This class represents a single SCP transfer within the SSH Session. It implements the [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream) interface. 

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Flush)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadError)
* [WaitEOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitEOF)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Write)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteError)

## Properties
* [BytesAvailable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesAvailable)
* [BytesLeft As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesLeft)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Handle)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError)
* [ReadWindow As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadWindow)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Session)
* [WriteWindow As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteWindow)

## See also
* [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream)