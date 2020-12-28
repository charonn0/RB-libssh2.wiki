# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).SendCredentials

## Method Signatures
```vbnet
 Function SendCredentials(Username As String) As Boolean
 Function SendCredentials(Username As String, PublicKey As FolderItem, PrivateKey As FolderItem, PrivateKeyPassword As String) As Boolean
 Function SendCredentials(Username As String, PublicKey As MemoryBlock, PrivateKey As MemoryBlock, PrivateKeyPassword As String) As Boolean
 Function SendCredentials(Username As String, Agent As SSH.Agent, KeyIndex As Integer) As Boolean
 Function SendCredentials(Username As String, Key As SSH.AgentKey) As Boolean
 Function SendCredentials(Username As String, Password As String) As Boolean
```

## Parameters
### `SendCredentials(String)`
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username for interactive authentication.|

### `SendCredentials(String, FolderItem, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username to authenticate with.|
|`PublicKey`|FolderItem|A file containing the user's public key. (Can be `Nil`)|
|`PrivateKey`|FolderItem|A file containing the user's private key.|
|`PrivateKeyPassword`|String|The password used to unlock the `PrivateKey`.|

### `SendCredentials(String, MemoryBlock, MemoryBlock, String)`
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username to authenticate with.|
|`PublicKey`|MemoryBlock|A memory block containing the user's public key. (Can be `Nil`)|
|`PrivateKey`|MemoryBlock|A memory block containing the user's private key.|
|`PrivateKeyPassword`|String|The password used to unlock the `PrivateKey`.|

### `SendCredentials(String, SSH.Agent, Integer)`
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username to authenticate with.|
|`Agent`|[SSH.Agent](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent)|An instance of SSH.Agent.|
|`KeyIndex`|Integer|The index of the key which the agent should authenticate the session with.|

### `SendCredentials(Username As String, Key As SSH.AgentKey)`
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username to authenticate with.|
|`Key`|[SSH.AgentKey](https://github.com/charonn0/RB-libssh2/wiki/SSH.AgentKey)|An instance of `AgentKey` representing the specified key from the Agent's list of keys.|

### `SendCredentials(String, String)`
|Name|Type|Comment|
|----|----|-------|
|`Username`|String|The username to authenticate with.|
|`Password`|String|The password to authenticate with.|


## Return value
Returns `True` if the user was successfully authenticated.

## Remarks
Sends the user's credentials to the server.

### Key format
SSH2 private keys have no standard format. ssh.com uses one format, OpenSSH has an older and a newer format, PuTTY uses yet another, etc. In libssh2 keys must use the (older) OpenSSH format. You will need to convert your key if it is stored in a different format.

If libssh2 was built with libcrypto then the public key can be derived from the private key, and is therefore optional (pass `Nil` instead.)

## See also
* [Session.GetAuthenticationMethods](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.GetAuthenticationMethods)