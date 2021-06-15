# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).Session

## Class Declaration
```vbnet
 Protected Class Session
```

## Remarks
This class represents a SSH session. A session is a TCP connection over which SSH traffic is sent and received. A given session can multiplex any number of [Channels](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel) over its single TCP connection.

When you create a new instance of `Session` it is not connected. You must call `Connect()` to open the TCP connection and begin the SSH2 handshake. After the connection is established the user needs to log in. Before sending the user's credentials it is usually wise to compare the remote host's key fingerprint to a list of known hosts. 

## Example
This example creates a new session, connects to the remote server, verifies or adds the server's fingerprint to a list of known hosts, and finally authenticates to the server by sending a username and a password.

```vbnet
  Dim session As New SSH.Session()
  If Not session.Connect("ssh.example.com", 22) Then
    MsgBox("Unable to connect!")
    Return
  End If
  
  ' locate the user's known_hosts file (or supply your own)
  Dim f As FolderItem = SpecialFolder.UserHome.Child(".ssh")
  If f.Exists Then f = f.Child("known_hosts")
  If f.Exists Then
    Dim known As New SSH.KnownHosts(session)
    Call known.Load(f)
    If Not known.Lookup(session) Then
      If known.LastError = SSH.ERR_HOSTKEY_NOTFOUND  Then
        If MsgBox("Add this host's fingerprint?", 4 + 48, "Fingerprint not known!") <> 6 Then Return
      ElseIf known.LastError = SSH.ERR_HOSTKEY_MISMATCH Then
        If MsgBox("Accept the changed fingerprint?", 4 + 48, "Fingerprint has changed!") <> 6 Then Return
      End If
      known.AddHost(session)
      known.Save(f)
    End If
  End If
  
  If Not session.SendCredentials("username", "password") Then
    MsgBox("Invalid user/pass!")
    Return
  End If
```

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
* [GetActualAlgorithm](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetActualAlgorithm)
* [GetAuthenticationMethods](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAuthenticationMethods)
* [GetAvailableAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAvailableAlgorithms)
* [GetLastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetLastError)
* [GetRemoteBanner](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetRemoteBanner)
* [HostKeyHash](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.HostKeyHash)
* [KeepAlive](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.KeepAlive)
* [Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Poll)
* [SendCredentials](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SendCredentials)
* [SetFlag](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetFlag)
* [SetLocalBanner](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetLocalBanner)
* [SetPreferredAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetPreferredAlgorithms)

## Properties
* [Blocking As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Blocking)
* [Descriptor As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Descriptor)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Handle)
* [HostKey As MemoryBlock](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.HostKey)
* [HostKeyType As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.HostKeyType)
* [IsAuthenticated As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsAuthenticated)
* [IsConnected As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsConnected)
* [KeepAlivePeriod As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.KeepAlivePeriod)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError)
* [LastErrorMsg As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastErrorMsg)
* [NetworkInterface As NetworkInterface](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.NetworkInterface)
* [RemoteHost As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.RemoteHost)
* [RemotePort As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.RemotePort)
* [Timeout As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Timeout)
* [UseCompression As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.UseCompression)
* [Username As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Username)
* [Verbose As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Verbose)