# Policy schema

| Field                                            | Required | Description                                                                                     |
| ------------------------------------------------ | -------- | ----------------------------------------------------------------------------------------------- |
| `id`                                             | Yes      | Unique policy ID, for example a `urn:uuid:`                                                     |
| `type`                                           | Yes      | Always `DelegationPolicy`                                                                       |
| `name`                                           | No       | Display name                                                                                    |
| `createdAt`                                      | Yes      | Version date                                                                                    |
| `ruleset.capabilities[]`                         | Yes      | Each kind of authority. `name` must be unique. `schema.type` is `integer`, `array` or `boolean` |
| `ruleset.roles[]`                                | Yes      | At least one role, exactly one with `parentRoleId: null`                                        |
| `roles[].roleId`                                 | Yes      | Unique ID, referenced by credentials as `delegationRoleId`                                      |
| `roles[].label`                                  | Yes      | Display name shown in wallets and verification reports                                          |
| `roles[].parentRoleId`                           | Yes      | The role this one is delegated from, or `null` for the root role                                |
| `roles[].attributes`                             | Yes      | Credential attributes the role covers. `["*"]` means all                                        |
| `roles[].capabilityGrants[]`                     | Yes      | The role's limit for each capability, as a JSON schema                                          |
| `ruleset.delegationTarget`                       | Yes      | Must be `single-credential`                                                                     |
| `overallConstraints.maxDelegationDepth`          | Yes      | Integer from 0 to 9. A holder can delegate while this minus its role's level is greater than 0  |
| `overallConstraints.delegatedCredentialLifetime` | Yes      | `value` is a positive integer, `unit` is `days`, `months` or `years`                            |
| `overallConstraints.nestedRoleOnly`              | No       | If `true`, a holder can't delegate its own role, only roles below it                            |

A policy is rejected if any of these fail:

1. There is exactly one root role.
2. Every `parentRoleId` refers to an existing role.
3. Every grant names a capability in `capabilities`, and its `schema.type` matches the capability's.
4. Every grant is within the same grant of every ancestor role. For `integer`, `maximum` is set and is less than or equal to the ancestor's. For `array`, `items.enum` is a subset of the ancestor's.
5. A role only grants capabilities its ancestors also grant.
6. If neither role uses `["*"]`, a role's `attributes` are a subset of its ancestors'.

When a delegator narrows the policy at offer time, the narrowed copy must also pass these checks against the delegator's own policy, and its `maxDelegationDepth` and `delegatedCredentialLifetime` can't exceed the original. Name capabilities the way the verifier reads them, because verifiers look grants up by `capability` name in the delegation report.
