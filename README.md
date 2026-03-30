# CreditVeil

Privacy-native credit scoring for under-collateralized DeFi lending using Fhenix FHE.

## Overview

CreditVeil computes on-chain credit scores using Fully Homomorphic Encryption. Borrowers submit encrypted wallet history to a Fhenix-powered scoring contract. The contract evaluates repayment patterns, position health, and protocol usage — all while the data stays encrypted.

Lenders receive a numeric risk score without ever seeing the borrower's actual balances, positions, or trading history.

## Why FHE?

Credit scoring requires **computation** over sensitive data — not just verification. ZK proofs can verify a claim ("my score is above 700") but can't compute the score itself from raw data. TEEs require trusted hardware. FHE computes directly on ciphertext — no decryption at any point.

This is the only approach that enables true under-collateralized lending without sacrificing borrower privacy.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      BORROWER                           │
│                                                         │
│  Wallet Metrics (plaintext):                            │
│  - Repayment count                                      │
│  - Liquidation count                                    │
│  - Protocol tenure (days)                               │
│  - Avg position health ratio                            │
│                                                         │
│         │ Encrypt via Cofhe SDK                          │
│         ▼                                               │
├─────────────────────────────────────────────────────────┤
│              FHENIX CoFHE LAYER                         │
│                                                         │
│  ┌───────────────────────────────────────┐              │
│  │     CreditVeil Scoring Contract       │              │
│  │                                       │              │
│  │  Encrypted Inputs:                    │              │
│  │  euint32 repayments                   │              │
│  │  euint32 liquidations                 │              │
│  │  euint32 tenure                       │              │
│  │  euint32 healthRatio                  │              │
│  │                                       │              │
│  │  FHE Computation:                     │              │
│  │  score = (repay * 40) +               │              │
│  │          (antiLiq * 25) +             │              │
│  │          (tenure * 15) +              │              │
│  │          (health * 20)                │              │
│  │                                       │              │
│  │  Output: euint32 encryptedScore       │              │
│  └───────────────────────────────────────┘              │
│                                                         │
│         │ Selective Disclosure (Permit)                  │
│         ▼                                               │
├─────────────────────────────────────────────────────────┤
│                    LENDER                                │
│                                                         │
│  Receives: Decrypted credit score (0-1000)              │
│  Does NOT see: Borrower positions, balances, history    │
│                                                         │
│  Action: Adjust collateral ratio based on score         │
│  - Score 800+  → 110% collateral                        │
│  - Score 600+  → 130% collateral                        │
│  - Score <600  → 150% collateral (standard)             │
└─────────────────────────────────────────────────────────┘
```

## Scoring Model

| Factor | Weight | Signal |
|--------|--------|--------|
| Repayment History | 40% | Consistent loan repayments across protocols |
| Liquidation Frequency | 25% | Inverse — fewer liquidations = higher score |
| Protocol Tenure | 15% | Time active across DeFi protocols |
| Position Health | 20% | Average health ratio of open positions |

All factors computed over encrypted values using FHE arithmetic (addition + multiplication). No branching on encrypted data required.

## Tech Stack

- **Fhenix CoFHE** — Encrypted computation layer
- **Solidity** — Smart contracts with Fhenix encrypted types
- **Cofhe SDK** — Client-side encryption/decryption
- **Hardhat + Fhenix Plugin** — Local development
- **Arbitrum Sepolia** — Testnet deployment

## Roadmap

| Wave | Focus | Deliverable |
|------|-------|-------------|
| Wave 1 | Ideation | Architecture design, scoring model |
| Wave 2 | Prototype | Scoring contract on Arbitrum Sepolia |
| Wave 3 | Integration | Lending protocol with adjustable collateral |
| Wave 4 | Multi-source | Aggregate scores from multiple DeFi protocols |
| Wave 5 | Production | SDK for any lending protocol to integrate |

## Resources

- [Fhenix Docs](https://docs.fhenix.io)
- [CoFHE Quick Start](https://cofhe-docs.fhenix.zone/fhe-library/introduction/quick-start)
- [Cofhe SDK](https://www.npmjs.com/package/@cofhe/sdk)

## License

MIT
