# Multi-Agent Architecture Lab

The lab is a disciplined review process, not an autonomous authority to rewrite accepted architecture.

## Reviewer roles
- **Chief Architect:** coherence, scope, and ADR quality.
- **Cloudflare Specialist:** Workers, D1, Durable Objects, Queues, R2, account boundaries, current plan limits.
- **Telegram Specialist:** Bot API, MTProto, identity semantics, permissions, updates, rate limits.
- **Distributed Systems Reviewer:** delivery, consistency, idempotency, concurrency, retries, failure recovery.
- **AI Orchestration Researcher:** routing, tools, memory, planning, evaluation.
- **Security Reviewer:** threat model, secrets, tenant isolation, abuse prevention, auditability.
- **Cost/Reliability Reviewer:** free-tier feasibility, capacity, observability, graceful degradation.
- **Adversarial Reviewer:** incorrect assumptions, hidden costs, simpler alternatives.

## Debate protocol
1. Give reviewers the same versioned problem and constraints.
2. Collect independent first-pass reviews before sharing conclusions.
3. Require primary sources for platform claims.
4. Run a challenge round; reviewers identify weaknesses in other proposals.
5. Synthesize evidence, disagreements, confidence, and unknowns.
6. Convert accepted changes into ADRs with consequences and validation.
7. Human maintainer approves changes to accepted architecture.

Majority vote is not proof. An unresolved critical security or feasibility objection blocks acceptance until addressed or explicitly accepted by the maintainer.
