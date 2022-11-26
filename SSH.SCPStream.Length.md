# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SCPStream](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream).Length

## Property declaration
```realbasic
 Dim Length As UInt64
```

## Remarks
Returns the length of the file being transferred. This value is set in the [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Constructor) and cannot be changed thereafter. When uploading, this value is provided by you; when downloading, this value is provided by the server. 

Reading beyond the `Length` will return an empty string; writing beyond the `Length` will raise an exception.

## See also
* [SCPStream.Position](https://github.com/charonn0/RB-libssh2/wiki/SSH.SCPStream.Position)