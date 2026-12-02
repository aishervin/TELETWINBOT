# SHΞN™ TELETWIN BOT

**One mind. Multiple bodies. Shared reality.**

An open, community-driven reference architecture and agent-coder toolkit for designing a distributed, multi-identity Telegram agent governed by one logical AI leader.

> **Project status:** architecture and research foundation. This repository does not claim to contain a production-ready bot or deployment.

## Vision

Multiple Telegram identities (Bot API and user-account MTProto) act as independent bodies of one coherent agent. They coordinate through explicit protocols for shared conversation context, memory, tasks, events, policies, and quota accounting.

The design is intended to be portable, free-tier-aware, provider-neutral, reviewable, and adaptable by independent developers.

## Start with an agent coder

Clone this repository and open it in a supported coding-agent harness:

- **OpenCode:** run `/teletwin`
- **Claude Code:** run `/teletwin`
- Other agents: provide [agent-brief/TELETWIN.md](agent-brief/TELETWIN.md) and ask the agent to follow [AGENTS.md](AGENTS.md).

The command starts a guided discovery and architecture-planning session. It identifies requirements, resources, access prerequisites, platform constraints, and produces a tailored implementation blueprint. It does **not** deploy or create resources automatically.

## Architecture at a glance

- **AI Leader:** intent understanding, planning, routing, policy, model/tool selection.
- **Bodies / adapters:** independent Telegram Bot API identities and optional MTProto user-account identity.
- **Shared State Fabric:** canonical conversations, memory, events, tasks, audit trail, and quota ledger.
- **Execution Fabric:** Telegram actions, external tools, and AI model providers.
- **Agent Lab:** independent specialist reviews, adversarial debate, evidence, ADRs, and human approval.

See [architecture/overview.md](architecture/overview.md).

## Important technical boundaries

- Workers are suitable for event-driven Bot API gateways; do not assume they are always-on MTProto clients.
- MTProto hosting must be validated against networking, lifecycle, and library constraints. A persistent external runtime (such as Termux or a container host) is a supported design option.
- A shared quota ledger coordinates project usage; it cannot bypass Telegram, Cloudflare, or provider-enforced limits.
- Separate Cloudflare accounts are separate security and resource boundaries. Cross-account shared state requires an authenticated API/service.
- No tokens, session strings, login codes, API keys, or private user data belong in this repository.

## Repository map

```text
AGENTS.md                 Instructions for coding agents
architecture/             Reference architecture and system boundaries
specifications/            Draft protocol and data contracts
research/                  Feasibility questions and evidence
agent-lab/                 Multi-agent review process
agent-brief/               Portable prompt for any agent harness
.opencode/command/         OpenCode slash command
.claude/commands/          Claude Code slash command
decisions/ADR/             Architecture decision records
.github/                   Contribution and issue templates
```

## Participate

Open an issue, challenge assumptions, submit evidence-backed proposals, and help review the design. See [CONTRIBUTING.md](CONTRIBUTING.md) and [ROADMAP.md](ROADMAP.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
