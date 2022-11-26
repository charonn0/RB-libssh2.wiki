# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).SetPreferredAlgorithms

## Method Signature
```realbasic
 Sub SetPreferredAlgorithms(Type As SSH.AlgorithmType, Preferred() As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Type`|[AlgorithmType](https://github.com/charonn0/RB-libssh2/wiki/SSH.AlgorithmType)|The type of algorithm.|
|`Preferred`|String array|A list of one or more preferred algorithms in order of priority.|

## Remarks
Prior to calling [Session.Connect](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Connect), you may use this method to specify a list of acceptable algorithms for the specified `AlgorithmType`. If none of your preferred algorithms are supported by the server then the connection will fail. If any of the algorithms in the list are not supported by libssh2 then they are ignored.

## Example
```realbasic
  Dim session As New SSH.Session
  Dim prefs() As String = Array("ecdh-sha2-nistp384", "ecdh-sha2-nistp256", "rsa2048-sha256")
  session.SetPreferredAlgorithms(SSH.AlgorithmType.KeyExchange, prefs)
  If Not session.Connect("ssh.example.com", 22) Then
    Call MsgBox("Unable to establish SSH connection.", 16, "Connection failed")
  End If
```

## See also
* [Session.GetActualAlgorithm](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetActualAlgorithm)
* [Session.GetAvailableAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAvailableAlgorithms)
