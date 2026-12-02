# Shared Quota Ledger — Draft

## Purpose
Coordinate admission and usage accounting across bodies that share a project budget or provider account.

## Boundary
The ledger does not combine separate Cloudflare account quotas, increase Telegram limits, or bypass provider enforcement. Upstream systems remain authoritative.

## Quota key
Identify provider, service, provider-account reference (not credential), resource/operation, enforcement scope, time window/reset policy, local budget, known upstream limit, and evidence date/source.

## Reservation lifecycle
```text
REQUESTED -> RESERVED -> COMMITTED
                    \-> RELEASED
                    \-> EXPIRED
                    \-> UNKNOWN (reconcile before retry)
```

1. Estimate units/cost.
2. Atomically reserve against the shared budget.
3. Execute through the selected adapter.
4. Commit measured usage or release unused reservation.
5. If outcome is unknown, reconcile before retrying side effects.
6. Record upstream rate-limit responses and back off.

Different Cloudflare accounts have distinct provider-enforced quotas. A shared project budget can constrain both accounts but cannot transfer unused quota between them.
