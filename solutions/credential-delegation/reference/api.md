# API

Base URLs: `https://api-testnet.truvera.io` (sandbox) and `https://api.truvera.io` (production). Authenticate with `Authorization: Bearer <API_KEY>` unless noted. The full specification is at [swagger-api.truvera.io](https://swagger-api.truvera.io/).

## Delegation rules

| Method   | Path                           | Purpose                                                                |
| -------- | ------------------------------ | ---------------------------------------------------------------------- |
| `POST`   | `/delegation-rules`            | Create a rule set. Body: `name`, `policy`, `schemaIds` (at least one)  |
| `GET`    | `/delegation-rules`            | List rule sets. Query: `offset`, `limit` (max 64), `schemaId`          |
| `GET`    | `/delegation-rules/{policyId}` | Get the latest version, or a specific one with `?createdAt=YYYY-MM-DD` |
| `DELETE` | `/delegation-rules/{policyId}` | Delete a rule set and all its versions                                 |

A rule set returns `id`, `name` (1 to 256 characters), `createdAt` (version date, taken from the policy), `policy`, `schemaIds`, `created` and `updated`. Errors: `400` invalid policy, `401` unauthorized, `404` not found, `409` conflict or duplicate.

## Credentials

| Field                  | Purpose                                                |
| ---------------------- | ------------------------------------------------------ |
| `delegationPolicyId`   | The governing policy as a `data:application/json,` URI |
| `delegationRoleId`     | The holder's role in the policy                        |
| `rootCredentialId`     | ID of the credential at the top of the chain           |
| `previousCredentialId` | ID of the previous credential in the chain             |

| Method | Path                         | Purpose                                                        |
| ------ | ---------------------------- | -------------------------------------------------------------- |
| `POST` | `/openid/issuers`            | Create an OID4VCI issuer configuration for the root credential |
| `POST` | `/openid/credential-offers`  | Create an offer URL for that configuration                     |
| `POST` | `/credentials/{id}/revoke`   | Revoke a root credential                                       |
| `POST` | `/credentials/{id}/unrevoke` | Unrevoke a root credential                                     |

## Verification

| Method | Path                            | Purpose                                                                                   |
| ------ | ------------------------------- | ----------------------------------------------------------------------------------------- |
| `POST` | `/proof-templates`              | Create a template. Delegation fields: `delegationRequirements`, `cedarVerificationPolicy` |
| `POST` | `/proof-templates/{id}/request` | Create a proof request. Body: `did`, `nonce` (optional)                                   |
| `GET`  | `/proof-requests/{id}`          | Get the result: `verified`, `hasDelegation`, `delegationReport`                           |

`delegationRequirements` has one entry per requested credential, named after its `id` in `input_descriptors`. Each value can set `requireIssuer`, `issuer`, `role` and `capabilityGrants`.

| `delegationReport` field | Contents                                                                                                                                                                                                                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requirements[]`         | The requirements applied: `descriptorId`, `schemaId`, `requireIssuer`, `issuer`, `role`, `capabilityGrants`                                                                                                                                                                                     |
| `chains[]`               | One per delegated credential: `credentialId`, `delegationPolicyId`, `policy` (`id`, `name`, `version`, `ruleset`), `resolved`, `roleId`, `roleLabel`, `roleInferred`, `grantedCapabilities[]`, `constraints`, `delegatedAttributes[]`, `chainRefs` (`rootCredentialId`, `previousCredentialId`) |
| `context`                | `verifierDID`, `verifierName`, `verifierLogo`, `requestedAt`, `nonce`                                                                                                                                                                                                                           |

## Delegatable revocation

These endpoints don't use the API key.

| Method | Path                                                           | Auth                                                             | Purpose                                           |
| ------ | -------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------- |
| `POST` | `/delegatable-revocations/{registryId}`                        | `X-MOBILE-SPONSOR-KEY` header plus a DID-signed EdDSA bearer JWT | `create` (claim registry), `revoke` or `unrevoke` |
| `GET`  | `/delegatable-revocations/{registryId}/status-list-credential` | None                                                             | Get the StatusList2021 credential                 |

Request body: `action` (`create`, `revoke`, `unrevoke`), plus `credentialId` and `statusListIndex` (0 to 131071) for `revoke` and `unrevoke`. The JWT's `iss` is the controller DID, `aud` is the API base URL, and its `registryId`, `action`, `credentialId` and `statusListIndex` claims must match the body.
