# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).GetActualAlgorithm

## Method Signature
```realbasic
 Function GetActualAlgorithm(Type As SSH.AlgorithmType) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Type`|[AlgorithmType](https://github.com/charonn0/RB-libssh2/wiki/SSH.AlgorithmType)|The type of algorithm to query.|

## Return value
The negotiated algorithm for the specified `AlgorithmType`.

## Remarks
Once connected to a server, this method returns the negotiated algorithm for the specified `AlgorithmType`.

## See also
* [Session.GetAvailableAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAvailableAlgorithms)
* [Session.SetPreferredAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetPreferredAlgorithms)
