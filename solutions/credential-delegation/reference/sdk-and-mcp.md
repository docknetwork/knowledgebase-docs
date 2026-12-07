# SDK and MCP

## Web wallet SDK

Package: `@docknetwork/wallet-sdk-web`. Methods on the object returned by `initialize()`:

| Method                                                                                               | Used by   | Purpose                                                                           |
| ---------------------------------------------------------------------------------------------------- | --------- | --------------------------------------------------------------------------------- |
| `enableDelegation({ onOfferReceived?, onCredentialReceived? })`                                      | Both      | Route incoming delegation messages automatically. Returns an unsubscribe function |
| `createDelegationOffer({ issuerDID, credentialId, delegationPolicy, delegationRole, expiresInMs? })` | Delegator | Create and store an offer. `expiresInMs` defaults to 24 hours                     |
| `acceptDelegationOffer(offer)`                                                                       | Delegee   | Send a credential request to the delegator                                        |
| `handleMessage(message)`                                                                             | Both      | Process one OOB URL or DIDComm message manually                                   |
| `getDelegationDetails(credential)`                                                                   | Both      | Policy, role, chain, remaining depth and roles available to delegate              |

| Module export                                                  | Purpose                                                      |
| -------------------------------------------------------------- | ------------------------------------------------------------ |
| `createOOBInvitation(issuerDID, offer, { goal, issuerName? })` | Build the shareable invitation URL. `goal` is required       |
| `revokeDelegatableCredential(credential, ctx)`                 | Revoke a delegated credential the wallet issued              |
| `unrevokeDelegatableCredential(credential, ctx)`               | Undo a revocation                                            |
| `isDelegatableCredentialRevoked(credential)`                   | Check one credential. No auth needed                         |
| `isDelegationChainRevoked(credential, wallet)`                 | Check the credential and every delegated credential above it |
| `getDelegationChain(credential, wallet)`                       | Get the chain of credentials above a credential              |

`ctx` is `{ wallet, issuerDID, truveraApiConfigs: { apiUrl, authKey } }`. `authKey` is the sponsor key. To make delegated credentials revocable, set `wallet.dataStore.configs.truveraApi = { apiUrl, authKey }` before the wallet issues them.

## Wallet MCP server tools

For agents and backend services. Each tenant has its own wallet and DID.

| Tool                        | Arguments                                                                          | Purpose                                                                |
| --------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `create_delegation_offer`   | `credentialId`, `delegationPolicy`, `delegationRole`, `issuerDID?`, `expiresInMs?` | Create an offer and return the OOB invitation URL                      |
| `handle_delegation_message` | `message` (OOB URL string or DIDComm JSON object)                                  | Store a received offer, or process a request, credential or ack        |
| `accept_delegation_offer`   | `offerId`                                                                          | Send a credential request to the delegator                             |
| `list_delegation_offers`    | none                                                                               | Sent and received offers with their status                             |
| `get_delegation_details`    | `credentialId`                                                                     | Chain, policy, role, available sub-roles, remaining depth              |
| `list_credentials`          | none                                                                               | Credentials in the wallet, used to detect the new delegated credential |
| `respond_to_proof_request`  | `proofRequest`, `selectedCredentialIds?`, `autoSubmit?`, `interactive?`            | Build and submit a presentation                                        |
