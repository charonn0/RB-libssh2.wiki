# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SFTPEntryType

## Enumeration
```realbasic
Protected Enum SFTPEntryType
  File
  Directory
  Symlink
  Socket
  BlockSpecial
  CharacterSpecial
  Pipe
  Unknown
```

## Remarks
Used in the `SFPTDirectory` and `SFTPStream` classes to indicate the type of an entry in the directory listing.

## See also
* [SFTPDirectory.CurrentType](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPDirectory.CurrentType) property
* [SFTPStream.Type](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPStream.Type) property
