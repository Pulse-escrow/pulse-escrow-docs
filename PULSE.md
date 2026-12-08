# Pulse

**Conditional settlement & milestone escrow on Stellar (Soroban).**

Create an agreement → fund it → release money only when milestones are marked complete by an authorized resolver.

## Use cases

- Freelance / service work paid per milestone
- Supply-chain or logistics step payments
- Simple event-style contracts
- Any flow where capital should move only after proof or mutual agreement

## Repository structure

```
pulse/
├── contracts/pulse/     # Soroban contract
├── frontend/            # Next.js dashboard
├── scripts/
├── ISSUES.md
└── README.md
```

## Quick start — Contracts

```bash
cd contracts/pulse
cargo test
stellar contract build
```

## Quick start — Frontend

```bash
cd frontend
npm install
npm run dev
```

## Core flow

1. **Create** — Creator defines beneficiary, token, total amount, and milestones
2. **Fund** — Capital is locked in the contract
3. **Release** — Resolver marks milestones complete → funds go to beneficiary
4. **Complete** — When all milestones are released
5. **Cancel** — Creator + beneficiary can mutually unwind remaining funds

## Interface

| Function | Who | What |
|----------|-----|------|
| `initialize` | Admin | One-time setup |
| `create_agreement` | Creator | Open a new agreement |
| `fund` | Payer | Lock total amount |
| `release_milestone` | Resolver | Pay one milestone |
| `cancel` | Creator + Beneficiary | Mutual unwind |
| `get_agreement` | Anyone | Read state |

## Contributing

See ISSUES.md for ready-to-open Wave issues (Trivial / Medium / High).

## License

MIT
