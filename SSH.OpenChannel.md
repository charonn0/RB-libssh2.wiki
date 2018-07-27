# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).OpenChannel

## Method signature
```vbnet
 Protected Function OpenChannel(Session As SSH.Session, Type As String = "session", WindowSize As UInt32 = LIBSSH2_CHANNEL_WINDOW_DEFAULT, PacketSize As UInt32 = LIBSSH2_CHANNEL_PACKET_DEFAULT, Message As String = "") As SSH.Channel
 Protected Function OpenChannel(URL As String, KnownHostList As FolderItem = Nil, AddHost As Boolean = False) As SSH.Channel
```

### `OpenChannel(SSH.Session, String, UInt32, UInt32, String)`
|Name|Type|Comment|
|----|----|-------|
|`Session`|SSH.Session|The active session to open a channel through.|
|`Type`|String|Optional. The SSH subsystem the channel will be used for.|
|`WindowSize`|UInt32|Optional. The default size of the SSH window.|
|`PacketSize`|UInt32|Optional. The default size of a SSH packet.|
|`Message`|String|Optional. The message to send.|

### `OpenChannel(String, FolderItem, Boolean, String)`
|Name|Type|Comment|
|----|----|-------|
|`URL`|String|A fully qualified URL to open as an SSH channel.|
|`KnownHostList`|FolderItem|Optional. A list of known hosts to check the server against.|
|`AddHost`|Boolean|Optional. Whether to add the server to the list of known hosts.|

## Return value
An instance of [SSH.Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.SSHStream).

## Remarks
This convenience method opens an SSH channel to the remote server. 