# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SFTPSession

## Class Declaration
```realbasic
 Protected Class SFTPSession
```

## Remarks
This class represents a SSH File Transfer Protocol (SFTP) session. A single `SFTPSession` can perform multiple simultaneous file operations.

### File paths
When giving a file or directory name you can specify either an absolute path (i.e. the first character is `/`) or a path which is relative to the current `WorkingDirectory` (no leading `/`). Paths containing `..` and `.` are not supported. 

The `WorkingDirectory` will be initialized to `/home/username/` if such a directory actually exists. Otherwise the `WorkingDirectory` will point to the root directory of the server (`/`). If you intend to use relative paths then it behooves you to verify that the `WorkingDirectory` is what you expect it to be.

## Methods
* [Append](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Append)
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Close)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Constructor)
* [CreateStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.CreateStream)
* [CreateSymbolicLink](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.CreateSymbolicLink)
* [Get](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Get)
* [IsDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.IsDirectory)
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

```realbasic
  Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
  Dim sftp As New SSH.SFTPSession(session)
  Dim listing As SSH.SFTPDirectory = sftp.ListDirectory("/home/bob/desktop/")
  Dim download As SSH.SFTPStream = sftp.Get("/home/bob/desktop/file.txt")
  Dim upload As SSH.SFTPStream = sftp.Put("/home/bob/desktop/file2.txt")
```

## See also
* [SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue) class
* [SFTP examples](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples)