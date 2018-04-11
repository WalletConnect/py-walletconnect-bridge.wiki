## Public wallet address(es)
### Dapp:
1. Has selected a bridge to use
2. Requests a unique session token from the bridge
3. Generates a unique private key for this session
4. Creates a pairing QR code which holds:
    * bridge domain
    * unique session token
    * dapp's session private key
5. Begins long-polling bridge for the connecting mobile wallet's details using the unique session token

### Mobile wallet:
1. Scans in the QR code
2. Encrypts public wallet address(es) and its own public key with dapp's session private key
4. Pushes following info to bridge:
    * unique session token
    * encrypted public wallet address(es)
    * wallet push server webhook (optional)
    * FCM token (optional)
The mobile wallet's FCM token is stored temporarily on the bridge server associated with the unique session token. The dapp never gains access to the wallet's FCM token.