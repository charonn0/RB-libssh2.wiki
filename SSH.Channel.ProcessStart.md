# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel).ProcessStart

## Method Signature
```vbnet
 Function ProcessStart(Request As String, Message As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Request`|String|The type of request (`shell`, `exec`, or `subsystem`).|
|`Message`|String|The request.|

## Return value
Returns `True` if the remote process was started.

## Remarks
Runs the requested command, executable, or subsystem indicated by the `Request` parameter. Defined requests are `"exec"`, `"shell"`, or `"subsystem"`. The `Message` parameter contains request-specific data to pass to the process. Once the process is started you can read/write from its StdIn/Out/Err with the [Read](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Read) and [Write](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Write) methods.

If you need to wait for the process to exit so that you can read its exit code refer to the [WaitClose](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.WaitClose) method.

## See also
* [Channel.Execute](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.Execute)
* [Channel.RequestShell](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel.RequestShell)
* [RFC4254#6.5](https://tools.ietf.org/html/rfc4254#section-6.5)