### Design

The library is just a wrapper around existing crypto libraries, specifically NaCl and BoringSSL.
It makes it easier to use the NaCl primitives by making some assumptions.

The keys are automatically generated via the BoringSSL/LibreSSL `Rand_bytes()` function. The keys are then stored in a specific folder called `keys`.
The `keys` folder has access permission only from the user running the process. Group and rest of the world permissions are all set to zero. Whoever has access to the `keys` folder has access to the private keys and can therefore decrypt data.

In addition the key names are prefixed with a `context` string. The context string is assumed to be the hostname of the server. This avoids name collisions, but keep in mind that if you instantiate the CryptoEngine with a context that was already present, then it just load the existing keys.

The library also provides a method to serialize the encrypted message to bytes. These bytes can therefore be sent over the network.
On the receiving side the library offers the possibility to de-serialize back the bytes to a `Message` and then decrypt the content.