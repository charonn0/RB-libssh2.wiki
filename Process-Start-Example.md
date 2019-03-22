## Process Start Example
This example starts a command on the remote machine and reads from its StdOut stream: 

```vbnet
  Dim sh As SSH.Channel = SSH.OpenChannel("ssh://user:password@public.example.com/")
  Call sh.Execute("uptime")
  Dim result As String
  Do Until sh.EOF
    result = result + sh.Read(1024, 0) ' 0 indicates StdOut
  Loop
  sh.Close
```