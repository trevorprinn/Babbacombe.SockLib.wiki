# SockLib

Socklib is a .net 4.5 dll that manages data and file transfer transactions between a client and a server. The library is used at both the server and client side.

Each transaction consists of a request message sent by the client, and a reply message sent back from the server.

The operation is similar to that of a Web client/server, the server serving up data rather than pages. Each client object should be used for only one transaction. Once the reply is received it should be disposed of, and a new client object created to send further messages.