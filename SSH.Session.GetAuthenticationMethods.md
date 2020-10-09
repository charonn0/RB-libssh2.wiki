# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).GetAuthenticationMethods

## Method Signature
```vbnet
 Function GetAuthenticationMethods(Username As String) As String()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username to get authentication methods for.|

## Return value
Returns an array of accepted authentication methods.

## Remarks
Query the remote server for a list of authentication methods that the `Username` is eligible to use.

In the unlikely event that the server allows the user to log on without authenticating, calling this method will successfully log the user on and the returned list will be empty. Consequently and empty return value is not necessarily an error. You can check the [IsAuthenticated](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.IsAuthenticated) property to determine whether you're actually authenticated.