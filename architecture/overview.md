# Architecture Overview

## Vision
Multiple Telegram identities should expose one coherent logical agent. Each body retains its own identity and permissions; the central orchestrator coordinates intent, tasks, memory, policy, and routing.

## Logical planes
1. **Interaction:** Bot API and MTProto adapters receive/send events using their own identities.
2. **Orchestration:** AI leader interprets intent, plans, selects tools/adapters, enforces policy, and tracks tasks.
3. **Shared state:** canonical identity mapping, conversation references, memory, events, tasks, quota ledger, and audit records.
4. **Execution:** authorized Telegram actions, external APIs, model providers, and approved tools.
5. **Operations:** deployment, observability, secrets, costs, backups, and recovery.

## Conceptual topology

```mermaid
flowchart TB
  U[Users and Telegram conversations]
  subgraph B[Bodies / independent identities]
    A[Bot API identity A]
    C[Bot API identity B]
    D[MTProto user account adapter]
  end
  subgraph H[Logical central intelligence]
    G[Authenticated gateway]
    E[Canonical event and task router]
    L[AI leader and policy engine]
    M[Shared memory and conversation state]
    Q[Shared quota ledger]
    T[Tool and model registry]
  end
  X[Execution adapters]
  U <--> A
  U <--> C
  U <--> D
  A <--> G
  C <--> G
  D <--> G
  G <--> E
  E <--> L
  L <--> M
  L <--> Q
  L <--> T
  L <--> X
```

## Core invariants
- A canonical task/conversation can be reached through multiple authorized bodies.
- Every inbound event carries tenant, source identity, conversation, timestamp, and deduplication key.
- Every outbound action is checked against the selected identity's real capabilities and user authorization.
- Shared state is authoritative; gateway caches are disposable.
- Retries are idempotent or explicitly treated as potentially duplicating side effects.
- Credentials and sessions remain isolated even when intelligence is shared.
- Cross-account calls are authenticated, scoped, rate-limited, and auditable.

## Cloudflare topology
Workers are suitable event-driven gateways. Workers in separate Cloudflare accounts are separate deployments and security domains. They can communicate with a shared-state authority through an authenticated HTTPS API. D1, Durable Objects, Queues, and R2 are account/resource scoped; they are not automatically shared across accounts.

A single shared-state authority is the simplest initial design. Replication requires explicit consistency and conflict-resolution rules.

## MTProto placement
MTProto is the Telegram client protocol used by user accounts. A conventional client manages authorization/session state and often needs persistent network behavior. Do not assume a Worker is a suitable always-on host. Validate TCP behavior, lifecycle, reconnection, and library compatibility. A persistent user-controlled runtime such as Termux, VPS, or container can connect to the same authenticated gateway.

## Quota semantics
The ledger coordinates project budgets; upstream providers remain authoritative. Model quotas by provider, account, resource, enforcement scope, and time window. Reserve before work, reconcile after outcomes, and handle ambiguous results conservatively.

This is a hypothesis to be reviewed, not a validated production design.
