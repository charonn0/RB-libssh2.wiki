# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).MaxCount

## Property declaration
```vbnet
 Dim MaxCount As Integer = 256
```

## Remarks
`AddUpload()` and `AddDownload()` will raise an exception if this limit would be exceeded.
