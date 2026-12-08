# Pulse Escrow: Docs

**Everything you need to understand, build on and trust Pulse Escrow.**

Pulse Escrow is milestone-based escrow on Stellar: funds are locked up front and released only when work is approved, with on-chain disputes, arbitration and an insurance fund behind it. This repository is the knowledge base for builders, auditors, integrators and contributors.

## Start here

| If you want to... | Read |
|-------------------|------|
| Understand Pulse in 5 minutes | [Pulse overview](./PULSE.md) |
| See the full platform vision | [Platform overview](./PLATFORM.md) |
| See how the system fits together | [Architecture](./ARCHITECTURE.md) |
| Write or review contract code | [Smart contract guide](./guides/smart-contract-guide.md) |
| Understand milestone states | [Milestone state machine](./guides/milestone-state-machine.md) |
| Learn how disputes are settled | [Dispute resolution](./guides/dispute-resolution.md) |
| Review the security model | [Security policy](./SECURITY.md) and [checklist](./guides/smart-contract-security-checklist.md) |
| Handle an emergency | [Emergency pause](./EMERGENCY_PAUSE.md) and [runbook](./guides/runbook.md) |
| Integrate with Stellar | [Stellar integration](./guides/stellar-integration.md) |
| Deploy | [Deployment](./guides/deployment.md) |
| Contribute | [Contributing](./CONTRIBUTING.md), [Pulse contributing](./CONTRIBUTING-PULSE.md) and the [Pulse roadmap](./PULSE-ROADMAP.md) |

## What's covered

- **Protocol:** escrow lifecycle, milestones, multisig, recurring payments, oracles, governance, slashing, reputation scoring
- **Security:** threat model, audit report template, bug bounty, admin key management, certificate revocation
- **Operations:** deployment, disaster recovery, monitoring, incident runbooks, gas profiling
- **Integration:** API reference, event schema, webhooks, indexer guide
- **Frontend:** state management, testing, user guides

## Layout

```
README.md                  You are here
PULSE.md                   Pulse milestone escrow overview
PLATFORM.md                Full platform overview
ARCHITECTURE.md            System architecture
SECURITY.md                Security policy
EMERGENCY_PAUSE.md         Emergency pause procedure
CHANGELOG.md               Release history
CONTRIBUTING.md            How to contribute
guides/                    100+ topic guides, ADRs, runbooks, API docs
```

## Ecosystem

| Repo | What |
|------|------|
| [pulse-escrow-contract](https://github.com/Pulse-escrow/pulse-escrow-contract) | Soroban contracts |
| [pulse-escrow-frontend](https://github.com/Pulse-escrow/pulse-escrow-frontend) | Web app with Freighter wallet |
| [pulse-escrow-docs](https://github.com/Pulse-escrow/pulse-escrow-docs) | Documentation (you are here) |

## Improve the docs

Found something unclear or out of date? Open an [issue](https://github.com/Pulse-escrow/pulse-escrow-docs/issues) or a PR. Docs PRs are a great first contribution.

## License

MIT. See [LICENSE](./LICENSE).
