### Public key encryption

The way to use public key encryption is similar to the secret key encryption.
There is a helper method to do so.
However it's slightly more complicated because the crypto engine needs to have the remote server public key.

At the time of writing public signatures are not implemented yet, therefore if the public key is not delivered in a secure way, a MITM attack is possible.
We are working to fix this.
Until this is not done, we discourage to use this library with public/private key encryption.

