# Future Developments

## Encryption

As it stands the library is only suitable for use on a trusted LAN. The messages are sent in the clear, and anyone on the network using something like Wireshark can easily see the content of all messages. If used across the internet the server would be vulnerable to attack.

There are plans to include encryption facilities in the library. The design is not yet fixed, but it will probably be able to use any standard .net symmetric block cypher with a key known by the clients and the server. An IV would be automatically generated and sent by the client when it connects. This would mean that the delimiters for each message would be visible, but the message contents would be encrypted.

Alternatively, a stream cypher might be used, which would even hide the message delimiters. However, this would be cryptographically weaker, and it would be difficult to include an IV in the protocol. 