# Concepts

## Delegatable and delegated credentials

A **delegatable credential** is a credential that its holder is allowed to delegate. It carries:

* the delegation JSON-LD context `https://ld.truvera.io/credentials/delegation` in `@context`
* `delegationPolicyId`, which identifies the delegation policy that governs it
* `delegationRoleId`, the holder's role in that policy

A wallet treats a credential as delegatable only if `@context` includes the delegation context.

A **delegated credential** is the credential the delegee receives. It is issued and signed by the delegator, not by the original issuer. It carries the same policy and the role the delegator chose for the delegee, plus `rootCredentialId`, which points to the credential at the top of the chain.

A delegated credential is itself delegatable, so the delegee can delegate further if the policy allows it.

## Delegation policy

The delegation policy (also called a delegation ruleset) is a JSON document that sets the limits for every delegation under it. It has four parts:

| Part                 | What it defines                                                                                                |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| `capabilities`       | The kinds of authority that exist, for example "Max spend" or "Product categories", each with a JSON schema    |
| `roles`              | A tree of roles. Each role has a `parentRoleId` and `capabilityGrants` that set its limits for each capability |
| `delegationTarget`   | What a delegation produces. Currently always `single-credential`                                               |
| `overallConstraints` | `maxDelegationDepth` and `delegatedCredentialLifetime`                                                         |

See the delegation policy schema in the reference section for every field.

## Narrowing only

Authority can only shrink as it moves down the chain. This is enforced in three places:

* **In the policy:** a child role's grants must be within its parent's. An integer grant's `maximum` must be less than or equal to the parent's, and an array grant's `items.enum` must be a subset of the parent's.
* **When the delegator creates an offer:** the delegator can pass the policy as is or a narrowed copy. The wallet rejects a copy that grants more than the delegator's own policy.
* **At verification:** the verifier checks the presented credential against the policy and against its own delegation requirements.

## Roles and depth

Roles form a tree with exactly one root role (`parentRoleId: null`). The root role is at level 0, its children at level 1, and so on.

A holder can delegate only while `maxDelegationDepth` minus its role's level is greater than 0. In the example policy, `maxDelegationDepth` is 1. Lisa holds the root role (level 0), so she can delegate. Atlas holds a level 1 role, so he can't.

## The delegation chain

Each delegated credential points back to the credential at the top of the chain through `rootCredentialId`. When the delegee presents the delegated credential, the chain goes with it, so the verifier can trace authority back to the original issuer.

## Revocation

Two revocation mechanisms work together:

* **The root credential** is issued by the Truvera API, and the issuer revokes it with the standard credential revocation endpoints.
* **Delegated credentials** are issued by delegators, so they use a delegatable revocation registry: a `StatusList2021` status list that the delegator controls. The delegator's wallet allocates a status entry when it issues the delegated credential and can revoke or unrevoke it later.

A delegated credential is treated as revoked if it, or any credential above it in the chain, including the root, is revoked. Revoking the root credential revokes the entire chain.

## Delegator-initiated and delegee-initiated flows

This guide covers the delegator-initiated flow: the delegator creates an offer and the delegee accepts it. The wallet SDK also supports the reverse, where the delegee sends a delegation request and the delegator approves it.
