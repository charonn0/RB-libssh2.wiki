## Basic examples
* [Creating a SSH session](https://github.com/charonn0/RB-libssh2/wiki/SSH-Examples)
* [SFTP](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples)
  * [Download](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#download)
  * [Recursive download](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#recursive-download)
  * [Upload](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#upload)
  * [Recursive upload](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#recursive-upload)
  * [Directory listing](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#list-directory)
  * [Get file permissions](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#read-file-permissions)
  * [Set file permissions](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#write-file-permissions)
* [Execute a command line](https://github.com/charonn0/RB-libssh2/wiki/Process-Start-Example)
* [TCP tunneling](https://github.com/charonn0/RB-libssh2/wiki/TCP-Tunneling)
  * [Connect](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel#connect-example)
  * [Listen (single connection)](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel#listen-example)
  * [Listen (multiple connections)](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener#example)
* [SCP](https://github.com/charonn0/RB-libssh2/wiki/SCP-Examples)
  * [Download](https://github.com/charonn0/RB-libssh2/wiki/SCP-Examples#download)
  * [Upload](https://github.com/charonn0/RB-libssh2/wiki/SCP-Examples#upload)

## Putting it all together
This example demonstrates how to use a single `SSH.Session` instance to conduct several different kinds of operations. It uploads a file (`file.zip`) to a Unix-like server, extracts it, runs an `install.sh` script as root, and then deletes all the temporary files and folders it created during the install. 

For the sake of clarity, most operations which can fail are assumed to have succeeded.

```realbasic
  Dim session As SSH.Session = SSH.Connect("ssh.example.com", 22, "username", "password")
  Dim sftp As New SSH.SFTPSession(session)
  sftp.MakeDirectory("somefolder") ' resolves to ~/somefolder/
  sftp.WorkingDirectory = "somefolder" 
  
  ' upload the file to ~/somefolder/
  Dim f As FolderItem = GetFolderItem("C:\example\file.zip")
  Dim upload As SSH.SFTPStream = sftp.Put(f.Name)
  Dim local As BinaryStream = BinaryStream.Open(f)
  Do Until local.EOF()
    upload.Write(local.Read(1024 * 1024 * 32))
  Loop
  upload.Close()
  local.Close()
  
  ' unzip it into ~/somefolder/tmpdir/
  Dim sh As SSH.Channel = SSH.OpenChannel(session)
  Call sh.Execute("cd ~/somefolder && unzip file.zip -d tmpdir")
  Do
    Call sh.Poll()
    Call sh.Read(sh.BytesReadable, 0) ' ignore the output
  Loop Until sh.EOF()
  sh.Close()
  
  ' run ~/somefolder/tmpdir/install.sh as root
  sh = SSH.OpenChannel(session)
  Call sh.Execute("cd ~/somefolder/tmpdir && echo mypassword | sudo -S ./install.sh")
  Do
    Call sh.Poll()
    Call sh.Read(sh.BytesReadable, 0) ' ignore the output
  Loop Until sh.EOF()
  sh.Close()
  
  ' rm -rf ~/somefolder/tmpdir/*
  sftp.RemoveDirectory("tmpdir", True)
  ' rm ~/somefolder/file.zip
  sftp.RemoveFile(f.Name)
  ' change to parent directory; resolves to ~/ in this case
  sftp.WorkingDirectory = ".."
  ' rmdir ~/somefolder/
  sftp.RemoveDirectory("somefolder")

  sftp.Close()
  session.Close()
```