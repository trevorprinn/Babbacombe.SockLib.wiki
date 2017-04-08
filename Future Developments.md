# Future Developments

## Encryption

The encryption facilities are currently only available if both ends are running on Windows and using .net. This is because the Diffie-Hellman implementation used has never been ported to Mono. Hopefully, at some point it will be and encryption can be added to Android and iOS. If I need it before then, I may do the port myself.

Alternatively, I may add a facility to handle pre-shared keys.