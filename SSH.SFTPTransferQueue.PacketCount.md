# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[SFTPTransferQueue](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue).PacketCount

## Property declaration
```realbasic
 PacketCount As Integer = 1
```

## Remarks
The number of SFTP packets to exchange per transfer in a call to [PerformOnce()](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.PerformOnce). Packets are `SFTP_MAX_PACKET_SIZE`(32KB) bytes long.
