### CryptoEngine Initialization

In order to use the encryption/decryption functions the `CryptoEngine` object needs to be initialized first.

All what you need to pass to its constructor is a context string. The context string can be anything. The context string is then used to prefix the name of the files containing the secret keys and the public/private key pair.
If you re-initialize the `CryptoEngine` object with the a context you used previously it will just load the existing keys.
This can be used to encrypt with a secret key the communication between two servers.
Just have the same CryptoEngine context on both server and then copy over, securely, to one server, the secret key.


```
// This is how to initialize the CryptoEngine object
// There can be many initialization of the CryptoEngine object with different context
// For each context the engine will create different keys
// Instead if you re-initialize the engine with the same context then it will load the current keys.
// The CryptoEngine object is thread safe, after it has been correctly initialized
// If the CryptoEngine fails to initialize it throws an exception.

#include <cryptoengine.h>
#include <string>

std::string context("peer1.example.com");

CryptoEngine engine(context);

// now you can use the public method of the engine object
```