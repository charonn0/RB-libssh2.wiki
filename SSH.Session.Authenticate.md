# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.EasyHandle).Authenticate

## Event Signature
```vbnet
 Event Function Authenticate(Name As String, Instruction As String, Prompt As String, ByRef Response As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The user being authenticated.|
|Instruction|String|The authentication instruction.|
|Prompt|String|The authentication prompt.|
|Response|String|Passed by reference, the authentication response.|

## Return value
Return True if the authentication response was copied into the Response parameter.

## Remarks
Raised when additional authentication is needed, e.g. 2-factor auth.

## See also
* [Session.SendCredentials](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.SendCredentials)