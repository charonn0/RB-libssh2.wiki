# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).KnownHosts

## Class Declaration
```xojo
 Protected Class KnownHosts
```

## Remarks
This class represents a list of known SSH servers. 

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

```xojo
  Dim session As New SSH.Session()
  If Not session.Connect("ssh.example.com", 22) Then MsgBox("Unable to connect!")
  
  ' locate the user's known_hosts file (or supply your own)
  Dim f As FolderItem = SpecialFolder.UserHome.Child(".ssh")
  If f.Exists Then f = f.Child("known_hosts")
  If f.Exists Then
    Dim known As New SSH.KnownHosts(session)
    Call known.Load(f)
    
    If Not known.Lookup(session) Then
      Select Case known.LastError
      Case SSH.ERR_HOSTKEY_NOTFOUND
        If MsgBox("Add this host's fingerprint?", 4 + 48, "Fingerprint not known!") <> 6 Then Return
        
      Case SSH.ERR_HOSTKEY_MISMATCH
        If MsgBox("Accept the changed fingerprint?", 4 + 48, "Fingerprint has changed!") <> 6 Then Return
        
      Else
        Call MsgBox("Unable to verify fingerprint.", 16, "Unknown error")
        Return
        
      End Select
      
      known.AddHost(session)
      known.Save(f)
    End If
  End If
  
  ' proceed with the session by sending the credentials
```