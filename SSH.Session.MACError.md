# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).MACError

## Event Signature
```vbnet
 Event Function MACError(Packet As MemoryBlock, PacketLength As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Packet|MemoryBlock|The packed that failed authentication.|
|PacketLength|Integer|The length in bytes of the `Packet`.|

## Return value
Return True to accept the packet anyway.

## Remarks
Raised when a packet can't be verified with the message authentication code.

