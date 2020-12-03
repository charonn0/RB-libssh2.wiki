# TCP Tunneling
## Remarks
Tunnels are a way for your app (the "client") to instruct the SSH server (the "intermediary") to establish or accept TCP/IP connections to or from a third-party server (the "peer"), using one or more of the intermediary's local network interfaces. When the peer accepts a connection from the intermediary, or the intermediary accepts a connection from the peer, the intermediary attaches the input and output of the connection to the input and output of a new SSH [Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel) using the SSH [Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session) it has with the client.

     Client(you) <---SSH---> Intermediary (SSH server) <---TCP---> Peer (www.example.com:80)

## See also
* [TCPTunnel](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel) class
* [TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener) class
* [Connect example](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel#connect-example)
* [Listen example (single connection)](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPTunnel#listen-example)
* [Listen example (multiple connections)](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener#example)



* [Channel](https://github.com/charonn0/RB-libssh2/wiki/SSH.Channel) class
* [TCPListener](https://github.com/charonn0/RB-libssh2/wiki/SSH.TCPListener) class