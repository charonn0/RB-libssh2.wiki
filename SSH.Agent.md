# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).Agent

## Class Declaration
```vbnet
 Protected Class Agent
```

## Remarks
This class communicates with an authentication agent service running on the local system. The agent service manages the user's SSH keys and authenticates to remote SSH servers on behalf of the SSH client. Access to a user's keys is granted when the user successfully signs in to the local machine. This relieves the user of having to type in their credentials every time a SSH session is begun, and relieves the SSH client of responsibility for securing user keys.

## Methods
* [Authenticate](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Authenticate)
* [Comment](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Comment)
* [Connect](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Connect)
* [Constructor](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Constructor)
* [Count](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Count)
* [Disconnect](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Disconnect)
* [Handle](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Handle)
* [LastError](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.LastError)
* [PublicKey](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.PublicKey)
* [Refresh](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Refresh)

## Properties
* [IsConnected](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.IsConnected)
* [Session As SSH.Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Agent.Session)
