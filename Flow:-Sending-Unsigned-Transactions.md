## Unsigned transaction details and transaction hash
### Dapp
1. Generates unsigned transaction details
2. Encrypts transaction details with session private key
3. Pushes unsigned transaction details to bridge with a unique transaction UUID
4. Begins long-polling bridge server for the transaction hash

If a wallet webhook has been provided, the bridge will send details to the wallet webhook, which can optionally send push notifications to the mobile wallet.

### Mobile wallet
1. If push notification received with transaction UUID, requests transaction details from bridge server using transaction UUID
2. Otherwise, requests list of transaction details from bridge server using unique session token
3. Decrypts transaction details with session private key
4. Displays full transaction details to user and requests TouchID approval
5. Signs transaction and executes
6. Pushes transaction hash to bridge server