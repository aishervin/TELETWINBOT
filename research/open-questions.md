# Open Research Questions

All answers should cite primary sources and distinguish verified facts from assumptions.

## Telegram
- Current Bot API limits by operation, bot, chat, and file path?
- Which user-account capabilities are unavailable through Bot API?
- Which MTProto libraries are maintained and compatible with candidate runtimes?
- Operational and policy implications of user-account automation?

## Cloudflare
- Current Workers plan limits affecting gateways and long-running work?
- TCP/socket behavior and lifecycle constraints in Workers and Durable Objects?
- Current D1, Durable Objects, Queues, and R2 Free limits?
- Cleanest authenticated cross-account shared-state topology?
- Which components require a persistent runtime?

## Distributed systems
- Which state needs strong consistency versus eventual consistency?
- How to reconcile duplicate events and ambiguous outbound outcomes?
- Tenant partitioning, deletion, retention, backup, and recovery?

## AI orchestration
- How are tool permissions scoped to the invoking identity?
- How is memory partitioned by tenant, user, and conversation?
- What evaluations detect routing errors and cross-conversation leakage?
- How to remain provider-neutral without losing provider-specific capabilities?

## Cost and sustainability
- Expected cost per active identity and task?
- Behavior when free-tier capacity is exhausted?
- Which components can be self-hosted or replaced without changing core protocols?
