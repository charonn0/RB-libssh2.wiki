# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).TCPTunnel

## Class Declaration
```realbasic
 Protected Class TCPTunnel
 Inherits SSH.Channel
```

## Remarks
This class represents a TCP/IP tunnel between your app and a third party using the SSH server as an intermediary. Traffic between your app and the SSH server is protected by SSH's encryption, however traffic between the SSH server and the third party is not.

To initiate an outbound connection from your app call the `Connect()` method. To wait for a single inbound connection from a third-party call the `Listen()` method; refer to the [TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener) class if you need to accept multiple connections.

## `Connect()` Example
This example forwards an HTTP request through the SSH server to `www.example.com:80`.

```realbasic
  Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
  Dim tunnel As New SSH.TCPTunnel(session)
  tunnel.RemoteAddress = "www.example.com" ' ssh server will connect to this third party
  tunnel.RemotePort = 80 ' ssh server will connect to this TCP port on the third party
  If Not tunnel.Connect() Then MsgBox("Unable to open tunnel.")

  ' write to the tunnel
  tunnel.Write( _
     "GET / HTTP/1.0" + EndOfLine.Windows + _
     "Host: www.example.com" + EndOfLine.Windows + _
     "Connection: close" + EndOfLine.Windows + EndOfLine.Windows)
  ' Connection: close instructs the web server to close the TCP connection
  ' after all data is sent. This causes TCPTunnel.EOF to be True. Note that
  ' many TCP based protocols keep the connection alive through multiple requests
  
  ' read from the tunnel
  Dim output As String
  Do Until tunnel.EOF
    If tunnel.PollReadable() Then
      output = output + tunnel.Read(tunnel.BytesReadable)
    End If
  Loop
```

## `Listen()` Example
This example instructs the SSH server to wait for a connection on port 8080. If a connection is received we read from it until EOF and just echo back anything that was sent.

```realbasic
  Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
  Dim tunnel As New SSH.TCPTunnel(session)
  tunnel.RemotePort = 8080  ' ssh server will listen on TCP port 8080
  tunnel.RemoteAddress = "" ' ssh server will listen on all of its TCP interfaces
  tunnel.Listen()
  
  Do Until tunnel.IsConnected Or tunnel.EOF
    Call tunnel.Poll()
  Loop 
  
  If tunnel.IsConnected Then
    Do Until tunnel.EOF
      If tunnel.PollReadable Then
        request = request + tunnel.Read(tunnel.BytesReadable)
        Exit Do ' pretend for the sake of example that everything arrived at once
      End If
    Loop
    
    tunnel.Write(request) ' just echo it back for this example
    tunnel.Close()
  End If
```

## Event definitions
* [Connected](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Connected)
* [DataAvailable](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.DataAvailable)
* [Disconnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Disconnected)
* [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Error)

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Close)
* [Connect](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Connect)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Constructor)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Flush)
* [Listen](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Listen)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Poll)
* [PollReadable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollReadable)
* [PollWriteable](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.PollWriteable)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Read)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadError)
* [WaitClose](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitClose)
* [WaitEOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitEOF)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Write)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteError)

## Properties
* [BytesReadable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesReadable)
* [BytesWriteable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.BytesWriteable)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Handle)
* [IsConnected As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.IsConnected)
* [IsListening As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.IsListening)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.LastError)
* [Listener As TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.Listener)
* [LocalInterface As NetworkInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.LocalInterface)
* [LocalPort As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.LocalPort)
* [ReadWindow As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.ReadWindow)
* [RemoteAddress As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.RemoteAddress)
* [RemoteBytesWriteable As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RemoteBytesWriteable)
* [RemotePort As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel.RemotePort)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Session)
* [WriteWindow As UInt32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WriteWindow)

## See also
* [Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel) class
* [TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener) class