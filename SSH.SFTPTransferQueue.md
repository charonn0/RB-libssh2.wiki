# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).SFTPTransferQueue

## Class Declaration
```vbnet
 Protected Class SFTPTransferQueue
```

## Remarks
This class makes it easy to perform many simultaneous transfers over SFTP.

Create a new instance of this class either in code with the New keyword or by dropping an Object onto a window and changing its Super to `SSH.SFTPTransferQueue`. Once created you may add downloads and uploads by calling the `AddUpload()` or `AddDownload()` methods, respectively.

Adding a transfer does not immediately begin transferring the file. For that you need to call the `PerformOnce()` method. `PerformOnce()` performs a little bit of each transfer on each call, raising the `Progress()` event for each one. If a transfer finishes then the `TransferComplete()` event is raised.

`PerformOnce()` will return `True` if there are any unfinished transfers remaining. Keep calling it until it returns False. You may also use the `Perform()` method which will trigger a timer that periodically calls `PerformOnce()`.

If `AutoClose=True` (the default) then both the remote SFTPStream and the local BinaryStream will have their `Close()` methods called automatically. If `AutoClose=False` then you must be sure to close the streams yourself at some point, typically in the `TransferComplete()` event.

Once a transfer completes and its `TransferComplete()` event returns it is automatically removed from the queue. You may also remove a transfer at any time by calling the `RemoveTransfer()` method. Removing a transfer effectively pauses it, and you may resume it by re-adding it to the queue.

While the SFTP and SSH protocols technically allow up to 2<sup>32</sup>-1 simultaneous transfers, very few, if any, actual SFTP servers will allow you to open more than a few hundred at a time. In addition the local system may limit the number of files your app can have open at once. The `MaxCount` property sets the maximum number of transfers the SFTPTransferQueue will allow at any one time. `AddDownload()` and `AddUpload()` will raise an exception if adding the transfer would exceed this limit.

`PacketCount` sets the maximum number of 32KB packets that each up/download will be allowed to transfer per call to `PerformOnce()`. Setting a large `PacketCount` will not improve transfer speeds, and may actually seriously slow it down. The default is 1 packet. 

## Event definitions
* [Progress](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.Progress)
* [TransferComplete](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.TransferComplete)

## Methods
* [AddDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddDownload)
* [AddUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AddUpload)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.Constructor)
* [Count](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.Count)
* [HasTransfer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.HasTransfer)
* [IsDownload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.IsDownload)
* [IsUpload](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.IsUpload)
* [Perform](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.Perform)
* [PerformOnce](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.PerformOnce)
* [RemoveTransfer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.RemoveTransfer)

## Properties
* [AutoClose As Boolean](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.AutoClose)
* [MaxCount As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.MaxCount)
* [PacketCount As Integer](https://github.com/charonn0/RB-libssh2/wiki/SSH.SFTPTransferQueue.PacketCount)

## See also
* [SFTP Examples: Recursive upload](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#recursive-upload)
* [SFTP Examples: Recursive download](https://github.com/charonn0/RB-libssh2/wiki/SFTP-Examples#recursive-download)
