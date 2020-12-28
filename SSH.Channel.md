# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).Channel

## Class Declaration
```vbnet
 Protected Class Channel
 Implements SSHStream
```

## Remarks
This class represents a single channel within the SSH Session. It implements the [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream) interface. A channel has at least one and possibly several (up to 2<sup>32</sup>) independent streams, identified by their stream ID. For example, if the channel represents the I/O streams of a program executing on the server then stream ID `0` represents StdIn and StdOut, while ID `1` represents StdErr.

## Event definitions
* [DataAvailable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.DataAvailable)
* [Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected)
* [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error)

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.EOF)
* [Execute](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Execute)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Flush)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Poll)
* [PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)
* [ProcessStart](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ProcessStart)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
* [ReadBuffer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadBuffer)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadError)
* [RequestShell](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RequestShell)
* [RequestTerminal](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RequestTerminal)
* [SetEnvironmentVariable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.SetEnvironmentVariable)
* [WaitClose](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitClose)
* [WaitEOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitEOF)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Write)
* [WriteBuffer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteBuffer)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteError)

## Properties
* [~~BytesAvailable As UInt32~~](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesAvailable)
* [~~BytesLeft As UInt32~~](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesLeft)
* [BytesReadable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable)
* [BytesWriteable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesWriteable)
* [DataMode As ExtendedDataMode](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.DataMode)
* [ExitStatus As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ExitStatus)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Handle)
* [IsOpen As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.IsOpen)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError)
* [ReadWindow As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadWindow)
* [RemoteBytesWriteable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RemoteBytesWriteable)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Session)
* [WriteWindow As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteWindow)

## Shared methods
* [~~CreateSCP~~](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.CreateSCP)
* [CreateTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.CreateTunnel)
* [Open](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Open)
* [~~OpenSCP~~](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.OpenSCP)

## Enumerations
* [ExtendedDataMode](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ExtendedDataMode)

## See also
* [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream)