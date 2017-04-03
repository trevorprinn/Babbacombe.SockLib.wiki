# Future Developments

## Encryption

As it stands the library is only suitable for use on a trusted LAN. The messages are sent in the clear, and anyone on the network using something like Wireshark can easily see the content of all messages. If used across the internet the server would be vulnerable to attack.

There are plans to include encryption facilities in the library. The design is not yet fixed, but will use Diffie-Hellman to negotiate a shared key (in a similar way to SSL), and then use this as the key for a symmetric stream cypher (which will probably be a block cypher with a block length of 1). There are classes supplied with .net for managing the Diffie-Hellman negotiation but, unfortunately, these have not been ported into Mono/Xamarin, so this facility will only be available when both ends are running on .net.  