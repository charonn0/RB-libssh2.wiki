# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).PasswordChangeRequest

## Event Signature
```vbnet
 Event Function PasswordChangeRequest(ByRef NewPassword As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|NewPassword|String|Passed by reference, the new password to set.|

## Return value
Return True to indicate that the new password was copied into the `NewPassword` parameter.

## Remarks
Raised when the server requires the user to change their password.
