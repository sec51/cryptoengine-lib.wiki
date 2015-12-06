### Design

The library is just a wrapper around existing crypto libraries, specifically NaCl and BoringSSL/LibreSSL.
It makes it easier to use the NaCl primitives by making some assumptions.

The keys are automatically generated via the BoringSSL/LibreSSL `Rand_bytes()` function. The keys are then stored in a specific folder called `keys` in base64 format.
The `keys` folder has access permission only from the user running the process. Group and rest of the world permissions are all set to zero. Whoever has access to the `keys` folder has access to the private keys and can therefore decrypt data.

Key lifecycle management is left to the user of the library. The keys should be rotate from time to time.

In addition the library at this point does no offer perfect forward secrecy. This should definitely be the next issue to work on. Basically the idea is to create a pub/priv key pair for sending an ephemeral key every time a communication with the remote peer is established. After the communication is interrupted, then delete the keys from memory.

In addition the key names are prefixed with a `context` string. The context string is assumed to be the hostname of the server. This avoids name collisions, but keep in mind that if you instantiate the CryptoEngine with a context that was already present, then it just load the existing keys.

The library also provides a method to serialise the encrypted message to bytes. These bytes can therefore be sent over the network.
On the receiving side the library offers the possibility to de-serialise back the bytes to a `Message`. If the decryption fails the library throws an exception.

The nonce is public and is generated via HKDF, a salt and a specific key for the HKDF and the same context is used as info parameter of the HKDF function.
In addition a counter is added at each call of the HKDF function to the `context` string. This generates random nonces.
Whenever the library is initialised the HKDF specific key and the salt are automatically re-generated. Nonces are public and is `enough` that they are different from each message sent. (bit of an oversimplification here...)
At the moment the library does not rotate the HKDF key and the salt when the max uint64 counter is reached. The library just assumes that before sending `9,223,372,036,854,775,807` messages to the same recipient, the process running the engine is restarted at least once. This is definitely an improvement needed.