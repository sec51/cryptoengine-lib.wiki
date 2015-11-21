### Secret key encryption

The same key must be available on the two endpoints (servers) you want to exchange data in a secure manner with.
You can start the process on one server and it will generate the secret key on this server. 
The secrete key is named something like: `CONTEXT_YOU_PASSED_TO_THE_ENGINE_secret.key`.

**IMPORTANT**: DO NOT COPY OVER ANY OTHER KEYS that the engine has generated !

Then copy it over to the other one and initialize the CryptoEngine with the same context.
In this way the secret key will be the same for both servers.

The secret key has the context string as prefix, so for instance if the context is set to `peer1.example.com` then the secret key file is named: `peer1.example.com_secret.key`

To encrypt, once you have initialized the CryptoEngine and the secret keys are the same:

```
#include <cryptoengine.h>
#include <string>

// On the SENDER SIDE
// the CryptoEngine context
std::string context("peer1.example.com");

// Initialize the crypto engine - this can be done just once and if successfully init then re-use it
CryptoEngine engine(context);

// Message to be encrypted
std::string clear_text("This message is just jibber jabber, can you decrypt it ?");

// Build the Message Object (this will automatically set the clear text, the message type and the message version)
// this is done to support different parsing on the recipient side in case of different message types
Message clear_text_message(clear_text);

// Actual encryption
EncryptedMessage encrypted_message = crypto.Encrypt(clear_text_message);

// Serialize it to bytes (to simulate sending it via the network)
std::vector<unsigned char> encrypted_message_bytes = encrypted_message.ToBytes();

// ==============================================
// Send them over the network SENDER => RECIPIENT
// ==============================================

// On the RECIPIENT SIDE
// Init the CryptoEngine context
std::string context_recipient("peer1.example.com");

CryptoEngine engine_recipient(context_recipient);

// Deserialize it back on the other side
EncryptedMessage deserialized_encrypted_message = EncryptedMessage::FromBytes(encrypted_message_bytes);

// Decrypt
Message decrypted_message = engine_recipient.Decrypt(deserialized_encrypted_message);

```