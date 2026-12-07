# Credential delegation

Credential delegation lets the holder of a credential, the **delegator**, pass part of its authority to someone else, the **delegee**. The delegee gets a new credential that is cryptographically linked to the original and can only do less, never more.

A verifier can then check who the delegee is acting for, what the delegee is allowed to do, and that nobody in the chain has had their authority revoked.

## When to use it

Use delegation whenever one party acts for another and the receiving side needs proof of that authority. Four patterns cover most uses:

| Pattern               | Delegator       | Delegee          | Example                                                                                                        |
| --------------------- | --------------- | ---------------- | -------------------------------------------------------------------------------------------------------------- |
| Organization to human | An organization | An employee      | A company gives its purchasing manager authority to place orders up to a spending limit                        |
| Human to human        | A person        | Another person   | A guardian authorizes a carer to act for a dependent, such as collecting prescriptions or signing school forms |
| Human to agent        | A person        | An AI agent      | An employee lets an AI purchasing agent submit orders for some product categories only                         |
| Agent to agent        | An AI agent     | Another AI agent | An orchestrator agent in a multi-agent system gives a sub-agent authority to request quotes but not to order   |

Real deployments often chain these patterns. The example in this guide is organization to human (Quotient to Lisa) followed by human to agent (Lisa to Atlas). Each extra hop in a chain needs its own role in the policy and a higher `maxDelegationDepth`.

If the holder only needs to prove facts about themselves, a regular credential is enough. Delegation is for passing on the ability to act.

## What you build

| Party     | Who it is                               | What they do                                                          | Truvera component               |
| --------- | --------------------------------------- | --------------------------------------------------------------------- | ------------------------------- |
| Issuer    | The organization that grants authority  | Defines the delegation policy and issues the root credential          | Truvera API                     |
| Delegator | The holder of a delegatable credential  | Creates an offer to pass on a subset of its authority                 | Wallet SDK or wallet MCP server |
| Delegee   | The person or agent receiving authority | Accepts the offer and presents the delegated credential               | Wallet SDK or wallet MCP server |
| Verifier  | The service the delegee acts with       | Requests a presentation and checks it against delegation requirements | Truvera API                     |

## Example used in this guide

Every section uses the same scenario:

* **Quotient** (issuer) gives its purchasing manager, **Lisa**, a Purchasing Authority credential. She can buy office supplies, IT peripherals and furniture, up to 5,000 per order.
* Lisa (delegator) delegates part of that authority to **Atlas**, Quotient's AI purchasing agent (delegee). Atlas can request quotes and submit orders for office supplies and IT peripherals, up to 1,000 per order. Atlas cannot delegate further.
* **Stockwell** (verifier), an office supplier, checks that Atlas is acting for Quotient within those limits before it accepts an order.

A working reference implementation of this flow is in the `apps/delegation` demo in the Truvera sales demos repository.
