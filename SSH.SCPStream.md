# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SCPStream

## Class Declaration
```realbasic
 Protected Class SCPStream
 Inherits Channel
 Implements SSHStream
```

## Remarks
This class represents a single SCP transfer within the SSH Session. It implements the [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream) interface. 

## Event definitions
* [DataAvailable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.DataAvailable)
* [Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected)
* [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error)

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Flush)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Read)
* [ReadBuffer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.ReadBuffer)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadError)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Write)
* [WriteBuffer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.WriteBuffer)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteError)

## Properties
* [BytesReadable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable)
* [BytesWriteable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesWriteable)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Handle)
* [IsOpen As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.IsOpen)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError)
* [Length As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Length)
* [Mode As Permissions](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Mode)
* [Position As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Position)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Session)

## See also
* [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream)
* [SCP Examples: Download](https://github.com/charonn0/RB-libssh2/wiki/SCP-Examples#download)
* [SCP Examples: Upload](https://github.com/charonn0/RB-libssh2/wiki/SCP-Examples#upload)