# Blockchain P2P Ledger — Distributed Ledger Implementation

![Solidity](https://img.shields.io/badge/Solidity-0.8.x-363636?logo=solidity) ![Ethereum](https://img.shields.io/badge/Ethereum-Blockchain-3C3C3D?logo=ethereum) ![License](https://img.shields.io/badge/License-MIT-green)

## Overview

A distributed peer-to-peer ledger implementation built from core blockchain principles. This project demonstrates fundamental blockchain architecture including cryptographic hashing (SHA-256), Merkle tree construction for transaction integrity, and a Proof-of-Work consensus mechanism — all implemented in Solidity as a smart contract on Ethereum.

## Key Features

- **SHA-256 Hashing** — Cryptographic block integrity using the industry-standard SHA-256 algorithm
- **Merkle Trees** — Efficient and tamper-evident transaction summarisation per block
- **Proof-of-Work (PoW) Consensus** — Mining mechanism requiring computational effort to validate new blocks
- **P2P Ledger** — Decentralised transaction recording without a central authority
- **Immutable Records** — Append-only ledger with cryptographic chaining between blocks

## Architecture

### Block Structure
Each block in the ledger contains:
- Block index and timestamp
- Transaction data
- Merkle root of transactions
- Previous block hash (chain link)
- Nonce (Proof-of-Work solution)
- Current block hash (SHA-256)

### Merkle Tree
Transactions within a block are hashed pairwise up a binary tree, producing a single Merkle root. Any tampering with a transaction invalidates the root and breaks the chain.

### Proof-of-Work
Miners must find a nonce such that the resulting block hash meets a difficulty target (leading zeros). This makes the chain computationally expensive to alter retrospectively.

## Technology Stack

| Tool | Purpose |
|------|---------|
| Solidity 0.8.x | Smart contract implementation |
| Ethereum | Deployment platform |
| Remix IDE | Development & testing environment |
| SHA-256 | Cryptographic hashing |

## Project Structure

```
├── Mycoin.sol    # Core distributed ledger smart contract
└── README.md
```

## Getting Started

1. Open `Mycoin.sol` in [Remix IDE](https://remix.ethereum.org)
2. Compile using Solidity 0.8.x compiler
3. Deploy to the JavaScript VM (in-browser) or Ethereum testnet via MetaMask
4. Interact using the Remix Deploy & Run interface to add transactions and mine blocks

## Core Concepts Demonstrated

- Cryptographic hashing for data integrity
- Linked-list style block chaining
- Merkle tree construction for efficient verification
- Consensus mechanism design (Proof-of-Work)
- Decentralised, trustless record-keeping

## Author

**Md Saifur Rahman Himal**
MSc FinTech (Distinction Candidate) | Blockchain & Distributed Systems
[LinkedIn](https://www.linkedin.com/in/md-saifur-rahman-himal-70a0941ba) | [GitHub](https://github.com/srhimal149)

## License

MIT License — feel free to use and adapt with attribution.
