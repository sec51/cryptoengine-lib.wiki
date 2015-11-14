### Secret key encryption

The same key must be available on the two endpoints (servers) you want to exchange data in a secure manner with.
You can start the process on one server and it will generate the secret key on this server. Then copy it over to the other one and initialize the CryptoEngine with the same context.
In this way the secret key will be the same for both servers.

The secret key has the context string as prefix, so for instance if the context is set to `peer1.example.com` then the secret key file is named: `peer1.example.com_secret.key`

To encrypt, once you have initialized the CryptoEngine and the secret keys are the same:

```
#include <cryptoengine.h>
#include <string>

// the CryptoEngine context
std::string context("peer1.example.com");

// Initialize the crypto engine - this can be done just once and if successfully init then re-use it
CryptoEngine engine(context);

// Message to be encrypted
std::string clear_text("This message is just jibber jabber, can you decrypt it ?");

// Actual encryption
Message encrypted_message = engine.Encrypt(clear_text);

// Serialize the message to bytes (to simulate sending it via the network)
std::vector<unsigned char> encrypted_message_bytes = encrypted_message.ToBytes();

// Deserialize it back
Message deserialized_encrypted_message = Message::FromBytes(encrypted_message_bytes);

// Decrypt
std::string decrypted_clear_text = engine.Decrypt(deserialized_encrypted_message);

```
