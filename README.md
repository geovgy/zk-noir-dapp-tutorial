# zk-noir-dapp-tutorial

A zero-knowledge dApp built with Noir circuits, Solidity smart contracts, and a React frontend.

This is an example of an ERC20 token with the ability to do zkWormholes (a simplified token version of [EIP-7503](https://eips.ethereum.org/EIPS/eip-7503)).

## How zkWormholes Work

![Tornado Cash vs zkWormhole diagram](assets/diagram.png)

**Tornado Cash** (left) works by pooling funds: you deposit ETH into a smart contract and later withdraw to a different address using a zero-knowledge proof. The contract acts as a mixer -- it holds everyone's deposits and releases them to proven recipients. The key primitives are:

- `blinded_recipient = hash(recipient, secret)`
- `commitment = hash(blinded_recipient, token_amount)`
- `nullifier = hash(secret, commitment)` (prevents double-spending)

**zkWormholes** (right) take a different approach. Instead, tokens are sent to a **burn address** derived from `hash(recipient, secret)` (last 20 bytes). Because no one controls this address, the tokens are effectively destroyed. The sender then generates a zero-knowledge proof showing they know the secret behind a valid burn, and the smart contract **mints new tokens** to the recipient. The key primitives are:

- `burn_address = hash(recipient, secret)` (last 20 bytes)
- `commitment = hash(burn_address, token_amount)`
- `nullifier = hash(secret, commitment)` (prevents double-claiming)

### Key Differences

Overall, they are the same except for 2 key differences on the contract mechanism:

| | Tornado Cash | zkWormholes |
|---|---|---|
| **Deposits** | Deposit into a mixer contract | Send to burn address without interacting with a mixer contract |
| **Withdrawals** | Withdraw existing token from the contract | Mint new tokens |

The zkWormhole approach has some privacy gains over mixers mainly with not knowing when someone is sending to a burn address for zkWormhole or just a normal transfer.

## Prerequisites

- [Bun](https://bun.com)
- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- [Nargo](https://noir-lang.org/docs/getting_started/quick_start) (v1.0.0-beta.18)

## 1. Build Circuits

```bash
cd circuits
bun run build
```

This compiles the Noir circuits. Then export the Solidity verifier and compiled circuit artifacts:

```bash
bun export-contracts
bun export-app
```

- `export-contracts` generates the Solidity verifier contract into `contracts/`
- `export-app` adds the compiled circuit artifacts to `app/`

## 2. Build Contracts

```bash
cd contracts
forge install
forge build
```

## 3. Deploy Contracts

```bash
forge script script/WormholeToken.s.sol
```

## 4. Run the App

```bash
cd app
```

Set the deployed `WormholeToken` contract address in the app configuration, then start the dev server:

```bash
bun run dev
```
