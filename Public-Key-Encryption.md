### Public key encryption

The way to use public key encryption is similar to the secret key encryption.
The only big difference is an object called the `VerificationEngine`

This object holds the remote peer (remote server) public key and signature (in case of public encryption with signature).

Therefore the key (or keys in case of signature verification) needs to be copied over **securely** to each server communicating with the remote peer.

```
#include <cryptoengine.h>
#include <string>

// Init the context strings
std::string context("peer1.example.com");
std::string context_recipient("remote-peer.example.com");

// This is the message peer1 will send to remote-peer
std::string clear_text("This message is just jibber jabber, can you decrypt it ?");

// Init the sender crypto engine
CryptoEngine crypto(context);

// Init the recipient verification engine (this loads the remote-peer keys based on the context)
VerificationEngine recipient_ver_engine(context_recipient);

// Encrypt the message with the remote-peer public key
EncryptedMessage encrypted_message = crypto.EncryptWithPublicKey(clear_text, recipient_ver_engine);

// Serialize it to bytes (to simulate sending it via the network. Basically these are encrypted bytes and can // be sent over an unsecured channel). The format is the following:

//       8 bytes                 N bytes
// | packet_size uint64_t | encrypted_bytes |
//
// The uint64_t bytes order is little endian

// With this format the recipient needs to wait for 8 bytes before being able to know how much more it needs to  // read from the socket for instance. After that the recipient can allocate a buffer of the exact size of the // encrypted bytes
std::vector<unsigned char> encrypted_message_bytes = encrypted_message.ToBytes();

// ==============================================
// Send them over the network SENDER => RECIPIENT
// ==============================================

// On the RECIPIENT SIDE
// Init the CryptoEngine context
std::string context("remote-peer.example.com");
std::string context_recipient("peer1.example.com");

// Init the recipient crypto engine (the local one in this case)
CryptoEngine crypto(context);
        
// Init the verification engine
VerificationEngine recipient_ver_engine(context_recipient);

// ### READ THE MESSAGE FROM THE SOCKET and place them into: encrypted_message_bytes

// Decrypt the message on the recipient side
Message decrypted = crypto.DecryptWithPublicKey(encrypted_message_bytes, recipient_ver_engine);

// You can now access the methods on the Message which give you by default:

// The message itself as std::string: message()
// The length of the message: length()
// The version of the message: version() (this is done to support different future versions of the crypto engine library)
// The type of the message: type() (this can be used to parse different contents of the message like for example JSON or XML on the recipient side)


```