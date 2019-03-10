# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).Session

## Class Declaration
```vbnet
 Protected Class Session
```

## Remarks
This class represents a SSH session. A given session can multiplex any number of [Channels](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel) over a single connection.

## Event definitions
* [Authenticate](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Authenticate)
* [DebugMessage](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.DebugMessage)
* [Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Disconnected)
* [IgnoreMessage](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IgnoreMessage)
* [MACError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.MACError)
* [PasswordChangeRequest](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.PasswordChangeRequest)
* [X11Open](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.X11Open)

## Methods
* [BlockInbound](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.BlockInbound)
* [BlockOutbound](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.BlockOutbound)
* [CheckHost](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.CheckHost)
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Close)
* [Connect](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Connect)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Constructor)
* [GetAuthenticationMethods](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAuthenticationMethods)
* [GetLastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetLastError)
* [GetRemoteBanner](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetRemoteBanner)
* [Handle](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Handle)
* [HostKeyHash](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.HostKeyHash)
* [KeepAlive](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.KeepAlive)
* [LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError)
* [Listen](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Listen)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Poll)
* [SendCredentials](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SendCredentials)
* [SetFlag](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetFlag)
* [SetLocalBanner](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetLocalBanner)

## Properties
* [Blocking As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Blocking)
* [Descriptor As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Descriptor)
* [HostKey As MemoryBlock](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.HostKey)
* [HostKeyType As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.HostKeyType)
* [IsAuthenticated As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsAuthenticated)
* [IsConnected As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsConnected)
* [KeepAlivePeriod As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.KeepAlivePeriod)
* [RemoteHost As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.RemoteHost)
* [RemotePort As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.RemotePort)
* [Timeout As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Timeout)
* [UseCompression As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.UseCompression)
* [Verbose As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Verbose)