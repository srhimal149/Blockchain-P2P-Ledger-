# Blockchain P2P Ledger — ERC-20 Token on Ethereum

![Solidity](https://img.shields.io/badge/Solidity-0.8.24-363636?logo=solidity) ![Ethereum](https://img.shields.io/badge/Ethereum-OpenZeppelin-3C3C3D?logo=ethereum) ![License](https://img.shields.io/badge/License-MIT-green)

## Overview

This repository contains a Solidity smart contract (`Mycoin.sol`) implementing a capped, burnable ERC-20 token named **"Pixel" (PXL)** deployed on the Ethereum blockchain. The contract demonstrates key blockchain principles: immutable on-chain state, cryptographically secured transactions, access control via `Ownable`, and a hard-coded supply cap enforced by the Ethereum consensus layer.

> **Note:** The contract in this repo (`Mycoin.sol`) is the ERC-20 token implementation. It represents the on-chain ledger aspect of a peer-to-peer token system — transactions are recorded immutably on the Ethereum distributed ledger (a production-grade P2P ledger with SHA-3 hashing and PoW/PoS consensus).
>
> ---
>
> ## Contract: `Mycoin.sol`
>
> ```
> Token Name:   Pixel
> Token Symbol: PXL
> Standard:     ERC-20 (ERC20Burnable + Ownable)
> Solidity:     ^0.8.24
> ```
>
> ### How Ethereum Provides the P2P Ledger Properties
>
> | Blockchain Property | Ethereum Implementation |
> |---------------------|------------------------|
> | **Cryptographic Hashing** | Keccak-256 (SHA-3) used for all transaction & block hashing |
> | **Distributed Ledger** | Replicated across thousands of Ethereum nodes globally |
> | **Immutability** | Once deployed, contract state cannot be tampered with |
> | **Consensus** | Ethereum Proof-of-Stake (post-Merge) |
> | **P2P Network** | Transactions broadcast across the Ethereum peer-to-peer network |
>
> ### Contract Features
>
> | Feature | Code |
> |---------|------|
> | Capped supply | `uint256 public immutable cap` |
> | Owner-only minting | `function mint(...) external onlyOwner` |
> | Burn mechanism | Inherited from `ERC20Burnable` |
> | Initial supply | Minted to deployer at construction |
>
> ---
>
> ## Deployment
>
> Deployed on **Ethereum Sepolia testnet** via Remix IDE + MetaMask.
>
> ```
> 1. Open Mycoin.sol in Remix IDE (https://remix.ethereum.org)
> 2. Compile with Solidity ^0.8.24
> 3. Import OpenZeppelin: @openzeppelin/contracts
> 4. Connect MetaMask (Sepolia testnet)
> 5. Deploy with initialSupply and cap constructor args
> ```
>
> ## Technologies Used
>
> | Tool | Purpose |
> |------|---------|
> | Solidity 0.8.24 | Smart contract language |
> | OpenZeppelin | ERC20Burnable + Ownable |
> | Remix IDE | Development & deployment |
> | MetaMask | Wallet & transaction signing |
> | Ethereum | Distributed P2P ledger |
>
> ## Author
>
> **Md Saifur Rahman Himal**
> MSc FinTech (Distinction Candidate) | Blockchain & Distributed Systems
> [LinkedIn](https://www.linkedin.com/in/md-saifur-rahman-himal-70a0941ba) | [GitHub](https://github.com/srhimal149)
>
> ## License
>
> MIT License
