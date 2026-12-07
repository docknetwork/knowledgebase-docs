# Glossary

| Term                            | Definition                                                                                                            |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Capability                      | A kind of authority defined in a policy, with a JSON schema, for example "Max spend"                                  |
| Capability grant                | A role's limit for one capability                                                                                     |
| Delegatable credential          | A credential whose holder may delegate it. It has the delegation context, `delegationPolicyId` and `delegationRoleId` |
| Delegated credential            | A credential issued by a delegator to a delegee, linked to the root by `rootCredentialId`                             |
| Delegation chain                | The sequence of credentials from the root credential to the delegated credential                                      |
| Delegation offer                | A delegator's proposal to give a role to a delegee, shared as an OOB invitation URL                                   |
| Delegation policy               | The JSON document that defines capabilities, roles and constraints. Also called a delegation ruleset                  |
| Delegation report               | The `delegationReport` a verifier gets with a proof request result                                                    |
| Delegation requirements         | The `delegationRequirements` a verifier sets in a proof template                                                      |
| Delegator                       | The holder that passes on part of its authority                                                                       |
| Delegee                         | The person or agent that receives delegated authority                                                                 |
| Delegation depth                | How many levels of delegation a policy allows, set by `maxDelegationDepth`                                            |
| Delegatable revocation registry | A status list controlled by a delegator's DID, used to revoke the credentials it delegates                            |
| OOB invitation                  | An out-of-band DIDComm message, shared as a URL, that starts the delegation exchange                                  |
| Role                            | A position in the policy's role tree, with its own capability grants                                                  |
| Root credential                 | The delegatable credential issued by the issuer, at the top of the chain                                              |
| Sponsor key                     | The key sent as `X-MOBILE-SPONSOR-KEY` to the delegatable revocation endpoints                                        |
