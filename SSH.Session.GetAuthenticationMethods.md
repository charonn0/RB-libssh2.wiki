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

In the unlikely event that the server allows the user to log on without a password, key, etc., this method will actually authenticate the user.