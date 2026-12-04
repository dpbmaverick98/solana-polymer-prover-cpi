# Solana Polymer Prover CPI Demo

This repository demonstrates how to generate cross-chain proofs of Solana program logs using Polymer Prover and verify them on EVM chains.

## Overview

This project showcases:

1. A Solana program that emits logs with a specific "Prove:" prefix
2. A client application to request state proofs from Polymer's API
3. A verification tool to validate these proofs on EVM chains (Base Sepolia)

## Project Structure

- `/programs/my_anchor_project/src/lib.rs`: The Solana program that emits provable logs
- `/app/simple-key-value-client.ts`: Client for emitting key-value logs on Solana
- `/app/request-proof.ts`: Client for requesting proofs from Polymer API
- `/app/validate-evm-proof.ts`: Client for validating proofs on EVM chains
- `/app/validate-proof-client.ts`: Client for validating proofs on Solana (alternative approach)

## Prerequisites

- Solana CLI and Rust toolchain
- [Bun](https://bun.sh/) (recommended) or Node.js
- Access to Solana Devnet
- Access to Base Sepolia testnet (for EVM verification)
- Polymer API key

## Setup

1. Install dependencies:
```bash
# Using Bun (recommended for speed)
bun install

# Or using npm
npm install
```

2. Build the Solana program:
```bash
anchor build
```

3. Deploy to devnet:
```bash
anchor deploy --provider.cluster devnet
```

## Usage

### 1. Emit a key-value log on Solana

```bash
# Using Bun
bun run emit-log "key-name" "value-data"

# Or directly
bun run app/simple-key-value-client.ts "key-name" "value-data"

# Using Node.js
ts-node app/simple-key-value-client.ts "key-name" "value-data"
```

This will:
- Initialize a logger account if needed
- Emit a provable log in the format: `Prove: program: PROGRAM_ID, HASH`, where `HASH` is the base64 keccak256 hash of the key, the value and the nonce (always 44 characters)
- Emit a normal log with the values: `Key: key-name, Value: value-data, Nonce: X`. It is not proven; it is there so you can read the values
- Return a transaction signature/ID

### 2. Request a proof from Polymer API

```bash
# Using Bun
bun run request-proof YOUR_TX_SIGNATURE PROGRAM_ID

# Or directly
bun run app/request-proof.ts YOUR_TX_SIGNATURE PROGRAM_ID

# Using Node.js
ts-node app/request-proof.ts YOUR_TX_SIGNATURE PROGRAM_ID
```

For example:
```bash
bun run request-proof 4WFZsBrnPnLFs5XrTd7jcuEXsHHaBAE2QdVHXABthA1ytwEyQ3SqW4z3kH5GZxBCNbMk23eigcx456NN28HGKe8z J8T7Dg51zWifVfd4H4G61AaVtmW7GqegHx3h7a59hKSa
```

This will:
- Request a proof from Polymer's API
- Poll until the proof is ready
- Save the proof to a file (e.g., `proof-167887.json`)

### 3. Verify the proof on an EVM chain

```bash
# Using Bun
bun run validate-evm PROOF_FILE_PATH KEY VALUE NONCE

# Or directly
bun run app/validate-evm-proof.ts PROOF_FILE_PATH KEY VALUE NONCE

# Using Node.js
ts-node app/validate-evm-proof.ts PROOF_FILE_PATH KEY VALUE NONCE
```

Example:
```bash
bun run validate-evm proof-167887.json key-name value-data 3
```

`KEY`, `VALUE` and `NONCE` are the values you logged. Without them the script only prints the proven hash.

This will:
- Connect to the Base Sepolia testnet
- Convert the base64 proof to hex format
- Verify the proof using Polymer's validator contract
- Display the validated log messages
- Check that the hash of `KEY`, `VALUE` and `NONCE` matches the proven message

## Key Components

### 1. Emitting Provable Logs

In your Solana program, log the hash of your values, not the values themselves:
```rust
let hash = hashv(&[
    &hashv(&[key.as_bytes()]).0,
    &hashv(&[value.as_bytes()]).0,
    &nonce.to_be_bytes(),
]);
msg!("Prove: program: {}, {}", ctx.program_id, STANDARD.encode(hash.0));
```

The "Prove: program: PROGRAM_ID," prefix is required for logs to be provable. The message after it is always 44 characters, whatever the size of the values.

On the EVM side the same hash is `keccak256(abi.encodePacked(keccak256(bytes(key)), keccak256(bytes(value)), uint64(nonce)))`. A contract should:
1. Join all returned `logMessages` in order. A proof covers the joined text, not how it is split.
2. Require the joined text to be exactly 44 characters.
3. Compare it with the base64 text of the hash of the values it was given.

### 2. Polymer API Configuration

The proof request API uses:
- URL: `https://proof.testnet.polymer.zone`
- API Key: Set in the `request-proof.ts` file or passed as an argument

### 3. EVM Validator Contract

The validator contract on Base Sepolia:
- Address: `0xabC91c12Bda41BCd21fFAbB95A9e22eE18C4B513`
- Function: `validateSolLogs(bytes calldata proof)`

## Why Bun?

This project uses [Bun](https://bun.sh/) for:
- Faster script execution than Node.js
- Built-in TypeScript support
- Better developer experience with faster package installation
- Improved performance for HTTP requests and file system operations

## Security Considerations

- Only finalized Solana transactions can be proved
- Proofs are valid for a limited time period
- The program ID emitting the logs must match the one used in the proof request

## License

MIT

