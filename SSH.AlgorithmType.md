# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).AlgorithmType

## Enum Declaration
```vbnet
Protected Enum AlgorithmType
  KeyExchange=0
  PublicKey=1
  ClientSideCipher=2
  ServerSideCipher=3
  ClientSideMAC=4
  ServerSideMAC=5
  ClientSideCompression=6
  ServerSideCompression=7
```

## Remarks
Used in the [Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session) class to query and set algorithms.

## See also
* [Session.GetActualAlgorithm](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetActualAlgorithm)
* [Session.GetAvailableAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAvailableAlgorithms)
* [Session.SetPreferredAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetPreferredAlgorithms)