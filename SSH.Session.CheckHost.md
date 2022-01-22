# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).CheckHost

## Method Signature
```xojo
 Function CheckHost(Hosts As SSH.KnownHosts, AddHost As Boolean) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Hosts`|[KnownHosts](https://github.com/charonn0/RB-libssh2/wiki/SSH.KnownHosts)|The list of known hosts to check.|
|`AddHost`|Boolean|If True, the session will be added to the list.|

## Return value
Returns True if the host+key were found (or added). Check [Session.LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.LastError) if it returns False.

## Remarks
Compares the current session to a list of known host+key combinations. 

If `AddHost=True` then the current session's host+key will be added to the list. 

If `AddHost=False` and the host+key of the current session were found in the list this method returns True. 