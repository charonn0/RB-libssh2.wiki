# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).TCPListener

## Class Declaration
```realbasic
 Protected Class TCPListener
```

## Remarks
This class instructs the SSH server to begin listening for inbound TCP connections on the [RemoteInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemoteInterface) and [RemotePort](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemotePort). If `RemoteInterface` is the empty string then the server will listen on all of its interfaces. If `RemotePort` is zero then the server will select a random ephemeral port to listen on; the `RemotePort` property will be updated to reflect the selected port after `StartListening()` returns successfully.

While listening, newly established [TCP connections](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel) will be passed to the `ConnectionReceived()` event. 

Calling the `StopListening()` method will discontinue listening for new connections but will not disturb connections that are already established.

## Example
This example is a console application that accepts connections forwarded from the server and echoes back anything sent over the connection:

```realbasic
Class App
Inherits ConsoleApplication
 Event Function Run(args() As String) As Integer
   Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
   Dim listener As New SSH.TCPListener(session)
   AddHandler listener.ConnectionReceived, WeakAddressOf ConnectionReceivedHandler
   listener.RemotePort = 80 ' the port that the SSH server should listen on
   listener.RemoteInterface = "127.0.0.1" ' the network interface that the SSH server should listen on

   listener.StartListening()

   Do Until Not listener.IsListening
     ' we must periodically Poll the listener for activity
     ' Poll() will automatically call StopListening() if an error occurs.
     listener.Poll()
   Loop
 End Function

 Private Sub ConnectionReceivedHandler(Sender As SSH.TCPListener, Connection As SSH.TCPTunnel)
  #pragma Unused Sender
  
  ' For this example, simply echo back whatever is sent over the connection
  
  Dim data As String = Connection.Read(Connection.BytesReadable)
  Connection.Write(data)
  Connection.Close
 End Sub

End Class
```

## Event definitions
* [ConnectionReceived](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.ConnectionReceived)
* [Error](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Error)

## Methods
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Constructor)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Poll)
* [StartListening](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.StartListening)
* [StopListening](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.StopListening)

## Properties
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Handle)
* [IsListening As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.IsListening)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.LastError)
* [MaxConnections As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.MaxConnections)
* [RemoteInterface As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemoteInterface)
* [RemotePort As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.RemotePort)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener.Session)

## See also
* [TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel) class