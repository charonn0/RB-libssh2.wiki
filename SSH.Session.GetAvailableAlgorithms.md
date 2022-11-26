# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).GetAvailableAlgorithms

## Method Signature
```realbasic
 Function GetAvailableAlgorithms(Type As SSH.AlgorithmType) As String()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Type`|[AlgorithmType](https://github.com/charonn0/RB-libssh2/wiki/SSH.AlgorithmType)|The type of algorithm to query.|

## Return value
An array of algorithms that are available on the client for the specified `AlgorithmType`. 

### Compression algorithms
If [Session.UseCompression](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.UseCompression) is `False` then the only listed compression algorithm will be `"none"`. `Session.UseCompression` is ordinarily set by `Session.Constructor()` based on a run-time check for the zlib library, but can be changed manually before actually connecting to a server.

## See also
* [Session.GetActualAlgorithm](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetActualAlgorithm)
* [Session.SetPreferredAlgorithms](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SetPreferredAlgorithms)
