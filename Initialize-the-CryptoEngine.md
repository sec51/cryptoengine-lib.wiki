### CryptoEngine Initialization

In order to use the encryption/decryption functions the `CryptoEngine` object needs to be initialized first.

All what you need to pass to its constructor is a context string. The context string can be anything. The context string is then used to prefix the name of the files containing the secret keys and the public/private key pair.
If you re-initialize the `CryptoEngine` object with the a context you used previously it will just load the existing keys.
This can be used to encrypt with a secret key the communication between two servers.
Just have the same CryptoEngine context on both server and then copy over, securely, to one server, the secret key.
