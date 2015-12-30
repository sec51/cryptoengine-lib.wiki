### Design

The library is just a wrapper around existing crypto libraries, specifically NaCl and BoringSSL/LibreSSL.
It makes it easier to use the NaCl primitives by making some assumptions.

Here the assumptions:

The keys are automatically generated via the BoringSSL/LibreSSL `Rand_bytes()` function when the crypto engine is initialised. 

If the crypto engine was initialised before, then it just loads the old keys. 

The keys are stored in a specific folder called `keys` in base64 format.

The `keys` folder has access permission only from the user running the process. Group and rest of the world permissions are all set to zero. Whoever has access to the `keys` folder has access to the private keys and can therefore decrypt data.

In addition the key names are prefixed with a `context` string. The context string can be the hostname of the server or it's unique identifier. Great care should be taken into consideration about the `context` because it's the property which avoids keys collisions.

Key lifecycle management is left to the user of the library. The keys should be rotate from time to time.

In addition the **library at this point does no offer perfect forward secrecy**. This should definitely be the next issue to work on. Basically the idea is to create a pub/priv key pair for sending an ephemeral key every time a communication with the remote peer is established. After the communication is interrupted, then delete the keys from memory.


The library also provides a method to serialise the encrypted message to bytes. These bytes can therefore be sent over the network.
On the receiving side the library offers the possibility to de-serialise back the bytes to a `Message`. If the decryption fails the library throws an exception.

The nonce is public and is generated via HKDF, a salt and a specific key for the HKDF and the crypto engine context itself are used as parameters for the HKDF function.

In addition a counter is added at each call of the HKDF function to the `context` string. This generates random nonces. So the combination of `context + counter`, different salt and hkdf key for each instance of the crypto engine should be enough to avoid generating the same nonce twice for the same message.

Whenever the library is initialised the HKDF specific key and the salt are automatically re-generated. Nonces are public and is `enough` that they are different from each message sent. (bit of an oversimplification here...)

### IMPORTANT

At the moment the library does not rotate the HKDF key and the salt when the max uint64 counter is reached. The library just assumes that before sending `9,223,372,036,854,775,807` messages to the same recipient, the process running the engine is restarted at least once. This is definitely an improvement needed.

In addition when public key encryption is used, the remote peer certificates are not validated. This means that the library can be subject to MITM attacks. One way to overcome this, is to copy the remote peer public key locally on the server used to communicate with the remote peer and initialise it via the VerificationEngine.