# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).SetPreferredAlgorithms

## Method Signature
```vbnet
 Sub SetPreferredAlgorithms(Type As SSH.AlgorithmType, Preferred() As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Type`|[AlgorithmType](https://github.com/charonn0/RB-libssh2/wiki/SSH.AlgorithmType)|The type of algorithm to query.|
|`Preferred`|String array|A list of preferred algorithms.|

## Remarks
Prior to calling `Session.Connect()`, you may use this method to specify a list of acceptable algorithms for the specified `AlgorithmType`.

## See also
* [Session.GetActualAlgorithm](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetActualAlgorithm)
* [Session.GetAvailableAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAvailableAlgorithms)
