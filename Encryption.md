# Encrypted messaging

The SockLib library has been designed to make it easy to encrypt the data it is sending. There is no need for the clients and server to have a shared secret (such as a hard coded key) because they are able to negotiate one themselves before they begin sending encrypted data.

**NB** The classes that are used in that initial negotiation have not yet been ported to Mono, and are therefore not available in Xamarin. This means that encryption is not available if either the client or the server is running on Mono, Android or iOS. If necessary, it could be added without the key generation, so that both ends would need to have a pre-defined shared key.

## Switching on encryption
To use encryption, set the `useCrypto` parameter to `true` when constructing the `Client` object, e.g.
~~~C#
using (var client = new Client("example.com", 10001, Modes.Transaction, true))
~~~
Encryption cannot be switched off once it is in use, and cannot be switched on after the connection has been opened. The server cannot enforce encryption.

Encryption will then be switched on during the `Open` call. Both the client and server objects have a `SupportsCrypto` property. If either of these if `false`, e.g. because the server is running on Android, it will not be possible to set up encryption. In that case the client's `UsingCrypto` property will be set to `false` during the `Open()` call.

~~~C#
using (var client = new Client("example.com", 10001, Modes.Transaction, true)) {
    // client.UsingCrypto will be true at this point	
    client.Open();
    if (!client.UsingCrypto) throw new Exception("Can't switch on encryption");
~~~
If `UsingCryto` is `true` after the `Open()` call, all further messages in both directions will be encrypted (the initial key negotiation managed by the library is not encrypted, of course), otherwise all messages will be sent as normal without encryption.

## Speed
The encryption cypher being used is not especially fast. If large amounts of data are being sent the transfer could take around a bit more than half as long again. On the other hand, because the message formats use delimiters, rather than requiring the length of data to always be specified by the application in advance, the library itself isn't exactly built for speed, but for convenience and ease of use.  

## Key Negotiation

**NB** To use the supplied encryption you don't need to know any more than that. These further notes just explain roughly how it works, and ways to increase the encryption strength.

The messages are encrypted using a symmetric key. Both ends need to know this key, but it obviously can't be communicated between them in the clear. It would be possible to implement it by hard coding the key into the applications containing the clients and server, or reading it from a file at both ends, but this would be annoying and prone to attack.

Instead, the library generates the same key at both ends without ever communicating it, and generates a different random key every time a connection is opened. This piece of magic is done using the Diffie-Hellman algorithm. Unfortunately, the class implementing this algorithm in .net has never been ported to Mono, so it is not yet available in Xamarin, which is why encryption is not currently available for apps running on Android and iOS.

The Diffie-Hellman class is used at both ends to generate a public/private key pair. Each end sends its public key to the other and, given both public keys and their own private key, they are both able to generate the same SHA512 key (for our purposes, this can be considered as 64 random bytes). This key is then used for actually encrypting the messages (the key pairs are discarded).

For more details on how public key encryption works, and a fascinating read generally, I recommend [Simon Singh's "The Code Book"](http://simonsingh.net/books/the-code-book/the-book/).

## Message encryption

Now that both ends have the same key, they can use it to encrypt the messages between them. They do this by generating a one time pad, and XOR-ing the data sent with it. Obviously, the key is only 64 bytes long, so if it were used repeatedly it wouldn't be a one time pad, and wouldn't be too hard to crack. The Tribble Cypher used deals with this by generating a new key from the old one every 64 bytes. SHA512 is a 64 byte hash key, so it takes a hash of the key (slightly modified to make cracking significantly harder) every 64 bytes, and then uses the hash as the new key.

## Security
The library doesn't provide the highest possible level of security, but very large amounts of data, on the order of 2^48 bits (around a quarter of a petabyte) would need to be sent on one connection using one key for it to be feasible to crack it in a reasonable time.

If an attacker knew what the plaintext being sent was, they could modify it in a predictable way by XORing their changes to the cyphertext en route, but they would already need to have a lot of information about the plaintext to do anything useful with that.

The default delimiter generator, `RandomDelimGen`, generates delimiters of random bytes of a random-ish length, by default generally somewhere between 50 and 64 bytes.

Another delimiter generator, `DebugDelimGen`, is provided for debugging purposes. This is intended for use with unencrypted connections, and makes it easier to see the delimiters when debugging. The delimiters it creates are in text form, and are 29 dashes followed by the string form of a GUID. The delimiters it generates contain a lot of known plaintext, which would make it very easy to work out most of the initial key, so it should never be used with an encrypted connection (although it does work, of course).   

The delimiter format can be changed by providing an object derived from `BaseDelimGen` to the static `DelimGen` property of `SendMessage`, or to the `Client`, `Server` or `ServerClient` objects. Any other implementation of `BaseDelimGen` can be provided, as long as it produces a set of bytes that are incredibly unlikely to appear in the data, and the set does not include `0x0A` ('\n'). For example, to use the provided debug generator throughout just add this anywhere in the client and server applications before sending any messages:
~~~C#
SendMessage.DefaultDelimGen = new DebugDelimGen();
~~~

If the `DelimGen` property of a `Client` object has not been set, `SendMessage.DefaultDelimGen` is used. If it has not been set for a `ServerClient`, `Server.DelimGen` is used, and if that has not been set `SendMessage.DefaultDelimGen` is used. Note that the delimiter should be set at both ends, as each can only set the delimiters for the messages it sends (they do not have to use the same generator class). 

There is a possible man in the middle attack on the initial key negotiation, as there is no way for either end to be absolutely certain it is not communicating through a 3rd party that has sent its own public keys to each of them, generated 2 SHA512 keys and is decrypting and re-encrypting the messages as they pass through. The way to prevent that would be to use SSL instead, but that would involve all the faff of setting up certificates.

When using `RandomDelimGen`, the library should provide a high level of security for almost every practical situation, and if you needed higher you would already have your own team of cryptographers.

## CryptoStream class
Internally, the library uses its own `CryptoStream` implementation, rather than the one supplied in `System.Security.Cryptography`. The .net implementation is designed for use with block cyphers, whereas the library is effectively using a stream cypher. The .net implementation also seems to assume that the underlying stream will be closed at the end of the message.

If the standard class is used the `Read` call on it will never return, because the underlying `NetworkStream` will still be open, and it doesn't seem to know that it has reached the end of a data packet. The Tribble cypher is a stream cypher (actually a block cypher with a block length of 1), and so the `CryptoStream` would ideally treat every byte as a block and send it through as soon as it is ready, but doesn't (some people think this is by design, others that it is a bug - I don't know).

The `CryptoStream` class in the library reads whatever is ready in the network stream, transforms it, and returns immediately from a `Read` call if there is any data available on the stream. It is not a general replacement for `System.Security.Cryptography.CryptoStream`, which contains a lot of other facilities; it is just sufficient for its use in this library.