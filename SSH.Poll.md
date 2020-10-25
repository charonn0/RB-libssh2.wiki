# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).Poll

## Method Signature
```vbnet
 Function Poll(Extends Stream As SSH.SSHStream, EventsMask As Integer, Timeout As Integer = 1000) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Stream`|`SSHStream`|The stream to poll.|
|`EventsMask`|`Integer`|A bitmask of one or more LIBSSH2_POLLFD_* constants. If `0` is passed then all event types are polled for.|
|`Timeout`|Integer|Optional. The length of time to wait for activity on the stream (in milliseconds).|

## Remarks
Polls the streams indicated by `EventsMask`. Returns a similar bitmask of `LIBSSH2_POLLFD_*` constants indicating which streams are ready and/or what kind of error events occurred.

If the `SSHStream` represents an `SFTPStream` then the `SFTPSession` which owns the stream will be polled.

## See also
* [Channel.Poll](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read)
