# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SFTPSession

## Class Declaration
```vbnet
 Protected Class SFTPSession
```

## Remarks
This class represents a SSH File Transfer Protocol (SFTP) session. A single `SFTPSession` can manage multiple simultaneous file operations.

## Methods
* [Append](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Append)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Constructor)
* [CreateStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.CreateStream)
* [CreateSymbolicLink](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.CreateSymbolicLink)
* [Get](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Get)
* [GetLastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.GetLastError)
* [IsSymbolicLink](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.IsSymbolicLink)
* [ListDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.ListDirectory)
* [MakeDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.MakeDirectory)
* [PathExists](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.PathExists)
* [Put](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Put)
* [ReadSymbolicLink](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.ReadSymbolicLink)
* [RemoveDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.RemoveDirectory)
* [RemoveFile](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.RemoveFile)
* [Rename](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Rename)

## Properties
* [Channel As SSH.Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Channel)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Handle)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastError)
* [LastStatusCode As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusCode)
* [LastStatusName As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.LastStatusName)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Session)
* [WorkingDirectory As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.WorkingDirectory)

## Example
This example opens an SFTP session and then creates a directory listing, a download, and an upload over it.

```vbnet
  Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
  Dim sftp As New SSH.SFTPSession(session)
  Dim listing As SSH.SFTPDirectory = sftp.ListDirectory("/home/bob/desktop/")
  Dim download As SSH.SFTPStream = sftp.Get("/home/bob/desktop/file.txt")
  Dim upload As SSH.SFTPStream = sftp.Put("/home/bob/desktop/file2.txt")
```