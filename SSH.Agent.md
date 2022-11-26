# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).Agent

## Class Declaration
```realbasic
 Protected Class Agent
```

## Remarks
This class communicates with a key management service running on the local system (the "agent"). The agent manages the user's SSH keys and authenticates to remote SSH servers on behalf of SSH-aware apps running as the same local user. Access to a user's keys is granted when the user successfully signs in to the local machine. This relieves the user of having to type in their credentials every time a SSH session is begun, and relieves the SSH-aware app of responsibility for securing user keys.

## Example
This example demonstrates how to use the `Agent` class to log on to a remote server.

```realbasic
  Dim session As New SSH.Session
  If Not session.Connect("ssh.example.com", 22) Then MsgBox("Can't connect!")
  Dim agent As New SSH.Agent(session)
  If Not agent.Connect() Then MsgBox("Can't contact agent!")
  If Not agent.Refresh() Then MsgBox("Can't get the key list!")
  Dim c As Integer = agent.Count - 1
  For i As Integer = 0 To c
    If session.SendCredentials("myusername", agent, i) Then
      MsgBox("Logged in successfully!")
      Exit For
    End If
  Next
  agent.Disconnect()
```

## Methods
* [Authenticate](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Authenticate)
* [Connect](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Connect)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Constructor)
* [Count](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Count)
* [Disconnect](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Disconnect)
* [GetIdentity](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.GetIdentity)
* [Refresh](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Refresh)

## Properties
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Handle)
* [IsConnected As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.IsConnected)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.LastError)
* [Path As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Path)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Session)
