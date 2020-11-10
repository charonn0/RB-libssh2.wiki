# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).GetAvailableAlgorithms

## Method Signature
```vbnet
 Function GetAvailableAlgorithms(Type As SSH.AlgorithmType) As String()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Type`|[AlgorithmType](https://github.com/charonn0/RB-libssh2/wiki/SSH.AlgorithmType)|The type of algorithm to query.|

## Return value
An array of algorithms that are available on the client for the specified `AlgorithmType`. 

## See also
* [Session.GetActualAlgorithm](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetActualAlgorithm)
* [Session.SetPreferredAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetPreferredAlgorithms)
