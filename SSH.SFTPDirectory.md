# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SFTPDirectory

## Class Declaration
```realbasic
 Protected Class SFTPDirectory
```

## Remarks
This class represents a directory listing operation over SFTP. 

[Create a new instance](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Constructor#remarks) and then read the `CurrentName`, `CurrentType`, `CurrentLength`, etc. properties to get metadata on the current item in the listing, then call `ReadNextEntry()` to load the next item. 

If the `SuppressVirtualEntries` property is set to `True` and the directory is empty then the `CurrentType` property will be `SFTPEntryType.Unknown` and the `CurrentIndex` property will be `-1`. If `SuppressVirtualEntries` is `False` then an empty directory will appear to contain two subdirectories.

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Close)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Constructor)
* [Count](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Count)
* [OpenFile](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.OpenFile)
* [OpenSubdirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.OpenSubdirectory)
* [ReadNextEntry](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.ReadNextEntry)

## Properties
* [AccessTime As Date](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.AccessTime)
* [CurrentAccessTime As Date](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentAccessTime)
* [CurrentIndex As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentIndex)
* [CurrentLength As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentLength)
* [CurrentMode As Permissions](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentMode)
* [CurrentModifyTime As Date](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentModifyTime)
* [CurrentName As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentName)
* [CurrentType As SFTPDirectory.EntryType](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentType)
* [FullPath As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.FullPath)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.LastError)
* [Mode As Permissions](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Mode)
* [ModifyTime As Date](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.ModifyTime)
* [Name As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Name)
* [Parent As SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Parent)
* [Session As SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.Session)
* [SuppressVirtualEntries As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.SuppressVirtualEntries)

## Example
This example is a console application that prints a file listing for a remote directory.
```realbasic
  Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
  If Not session.IsAuthenticated Then
    Print(session.LastErrorMsg)
    session.Close
    Return
  End If
  
  Dim sftp As New SSH.SFTPSession(session)
  Dim lister As SSH.SFTPDirectory = sftp.ListDirectory("/path/to/directory/")
  If lister = Nil Then
    Print(sftp.LastStatusName) ' not found, etc.
    sftp.Close
    session.Close
    Return
  End If

  Do
    If lister.CurrentType = SSH.SFTPEntryType.File Then
      Print(lister.CurrentName + " (" + Str(lister.CurrentLength) + " bytes)")
    Else
      Print(lister.CurrentName + " (DIR)")
    End If
  Loop Until Not lister.ReadNextEntry()
```

## See also
* [SFTPSession.ListDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.ListDirectory)
* [SFTPEntryType](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPEntryType)
* [SFTP Examples: Recursive download](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#recursive-download)