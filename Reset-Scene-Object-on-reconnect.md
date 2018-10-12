Steps to reproduce:
1. Have a networked object in a scene (object with NetworkIdentity)
2. Start your server
3. Start a client and connect to your server
4. Disconnect the client from the server, but don't shut down the client
5. Connect to the server again.

The object does not received the OnClientStart message.

Fixed in https://github.com/vis2k/Mirror/commit/be4b6a8adc31848fddffd60d6d1830a1d9090e4e