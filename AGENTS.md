# Instructions for AI coding agents

You are working in **SHΞN™ TELETWIN BOT**, an open architecture and research project—not a production bot implementation.

## Mission
Design, challenge, document, and eventually implement a portable multi-identity Telegram agent: one logical AI leader, multiple independently operated Telegram identities/gateways, and coordinated shared state.

## Required behavior
1. Read README.md, architecture/overview.md, and relevant specifications before proposing changes.
2. Start with discovery and a written plan. Ask only for genuinely missing information.
3. Separate facts, assumptions, hypotheses, and recommendations. Cite primary sources for current platform claims.
4. Prefer free-tier-aware and provider-neutral designs; never promise unlimited or permanently free operation.
5. Treat separate Cloudflare accounts as separate security/resource boundaries. Shared state requires an authenticated API boundary.
6. Treat Bot API and MTProto as distinct adapters with different identities, permissions, and operational constraints.
7. Do not assume a Worker is a suitable always-on MTProto client. Evaluate lifecycle, networking, reconnection, and library compatibility; consider persistent external runtimes.
8. A shared quota ledger coordinates usage; it cannot bypass upstream limits.
9. Design for idempotency, deduplication, retries, ordering, auditability, least privilege, and explicit authorization.
10. Never request or commit tokens, API keys, MTProto session strings, phone codes, or private data. Use secret managers and placeholders.
11. Never create cloud resources, deploy, alter accounts, send Telegram messages, or incur costs without explicit approval.
12. Keep this an architecture toolkit until the maintainer approves implementation.

## Meaningful change process
State the problem, constraints, alternatives, consequences, evidence, and validation criteria. Record substantial decisions as ADRs. Preserve unresolved disagreement; majority vote is not proof.

## Required planning output
Requirement summary; unknowns; resource/access checklist; topology and data flows; security and quota model; free-tier risks; phased plan; acceptance criteria; costs; and approval gates.

## Scope
The command /teletwin starts a guided architecture and implementation-planning session. It does not authorize immediate coding or deployment.
