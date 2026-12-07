# How it works

Delegation moves through six steps. The issuer and verifier work through the Truvera API, and the delegator and delegee work wallet to wallet.

![Authority flows from issuer to delegee; the verifier checks the whole chain](../../.gitbook/assets/assetsdelegation-flow.png)

| Step                                                     | Who               | Where it runs                   |
| -------------------------------------------------------- | ----------------- | ------------------------------- |
| 1. Define the policy: roles, capabilities, limits        | Issuer            | Truvera API                     |
| 2. Issue a delegatable root credential to the delegator  | Issuer            | Truvera API                     |
| 3. Create an offer for a role and share it               | Delegator         | Wallet SDK or wallet MCP server |
| 4. Accept the offer and receive the delegated credential | Delegee           | Wallet SDK or wallet MCP server |
| 5. Request and check a presentation                      | Verifier, delegee | Truvera API, wallet             |
| 6. Revoke the delegated credential                       | Delegator         | Wallet SDK, Truvera API         |

## Where each part runs

* **The Truvera API** stores policies, issues root credentials, runs verification and hosts the delegatable revocation registries.
* **Wallets** hold keys and credentials. The delegator's wallet signs the delegated credential, so delegation happens wallet to wallet, not through the API. Use the web wallet SDK (`@docknetwork/wallet-sdk-web`) for people and the wallet MCP server for AI agents. Both run the same delegation logic.
* **DIDComm messaging** carries the offer acceptance and the delegated credential between wallets through Truvera's relay.

{% hint style="warning" %}
The delegator's wallet must be listening for DIDComm messages when the delegee accepts. If it isn't, the delegee's request is never answered and no credential is issued. See step 3.
{% endhint %}
