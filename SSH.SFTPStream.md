# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SFTPStream

## Class Declaration
```realbasic
 Protected Class SFTPStream
 Implements SSHStream
```

## Remarks
This class represents a SFTP I/O Stream within a [SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession). It implements the [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream) interface. 

You will generally not create your own instances of this class. Instead use the references returned from methods like [SFTPSession.Get](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession.Get) or [SFTPDirectory.OpenFile](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.OpenFile).

## Methods
* [Close](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Close)
* [EOF](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.EOF)
* [Flush](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Flush)
* [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Read)
* [ReadBuffer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.ReadBuffer)
* [ReadError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.ReadError)
* [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Write)
* [WriteBuffer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.WriteBuffer)
* [WriteError](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.WriteError)

## Properties
* [AccessTime As Date](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.AccessTime)
* [Directory As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Directory)
* [FullPath As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.FullPath)
* [Handle As Ptr](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Handle)
* [IsReadable As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.IsReadable)
* [IsWriteable As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.IsWriteable)
* [LastError As Int32](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.LastError)
* [LastErrorName As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.LastErrorName)
* [Length As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Length)
* [Mode As Permissions](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Mode)
* [ModifyTime As Date](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.ModifyTime)
* [Name As String](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Name)
* [Parent As SFTPDirectory](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Parent)
* [Position As UInt64](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Position)
* [Session As SFTPSession](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPSession)
* [Type As SFTPEntryType](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Type)

## See also
* [SSHStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream)
