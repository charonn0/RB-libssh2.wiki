# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).KnownHosts

## Class Declaration
```realbasic
 Protected Class KnownHosts
```

## Remarks
This class represents a list of known SSH servers. When you connect to a server you can use this class to verify that the server fingerprint matches the one stored in the list. If the fingerprint doesn't match then you should show a big scary warning to the user and bail out. If the server isn't found in the list then you can add it. 

Verifying the server's fingerprint is optional, but strongly recommended, and should be done _before_ sending the user's credentials.

## Methods
* [AddHost](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.AddHost)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Constructor)
* [Count](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Count)
* [DeleteHost](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.DeleteHost)
* [Key](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Key)
* [Load](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Load)
* [Lookup](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Lookup)
* [Name](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Name)
* [Save](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Save)
* [StringValue](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.StringValue)
* [Type](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Type)

## Properties
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Handle)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.LastError)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts.Session)

## Example
This example connects to the remote server and then compares its fingerprint to a list of known hosts loaded from the user's home folder.

```realbasic
  Dim session As New SSH.Session()
  If Not session.Connect("ssh.example.com", 22) Then MsgBox("Unable to connect!")
  
  ' locate the user's known_hosts file (or supply your own)
  Dim f As FolderItem = SpecialFolder.UserHome.Child(".ssh")
  If f.Exists Then f = f.Child("known_hosts")
  If f.Exists Then
    Dim known As New SSH.KnownHosts(session)
    Call known.Load(f)
    
    If Not session.CheckHost(known, False) Then
      If session.LastError = SSH.ERR_HOSTKEY_NOTFOUND Then
        Call MsgBox("Fingerprint not known!", 16, "Unknown server")
        Return
        
      ElseIf session.LastError = SSH.ERR_HOSTKEY_MISMATCH Then
        Call MsgBox("Fingerprint has changed!", 16, "Security breach")
        Return
        
      ElseIf session.LastError <> 0 Then
        Call MsgBox("Unable to verify fingerprint.", 16, "Unknown error")
        Return
        
      End If
    End If
  End If
    
  ' proceed with the session by sending the credentials
```