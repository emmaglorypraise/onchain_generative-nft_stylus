# Squiggle NFTs Smart Contract

This repository contains the smart contract for minting Squiggle NFTs, a fully onchain generative NFT project, built using Rust and deployed on Arbitrum Nitro with Stylus.


### Features:
- **Mint Squiggle NFTs**: Users can mint unique Squiggle NFTs.
- **NFT Metadata**: Each Squiggle NFT contains unique, on-chain metadata.
- **Ownership and Transfer**: Full ownership and transferability of NFTs using ERC-721 standards.

## 🛠 Tools & Technologies
- **Arbitrum Nitro**: Layer 2 solution for Ethereum scalability.
- **Stylus**: WebAssembly-based framework for smart contracts.
- **Rust**: Programming language for the smart contract.


## Quick Start 
### Setup(if not done already)
nstall [Rust](https://www.rust-lang.org/tools/install), and then install the Stylus CLI tool with Cargo

```bash
cargo install --force cargo-stylus cargo-stylus-check
```

Add the `wasm32-unknown-unknown` build target to your Rust compiler:

```
rustup target add wasm32-unknown-unknown
```

You should now have it available as a Cargo subcommand:

```bash
cargo stylus --help
```

### Testing
1. Install Bun
```
curl -fsSL https://bun.sh/install | bash
```

2. Run tests using Bun:
```
bun test
```

## Deploying
1. Run Nitro Dev Node:
In a new terminal window, run the Nitro dev node:
```
./run-dev-node.sh
```
Leave this terminal running.

2. Deploy Smart Contract:
From the root of your Stylus project, run:
```bash
cargo stylus check
```

If successful, you'll see:
```bash
Finished release [optimized] target(s) in 1.88s
```

3. Estimate Gas for Deployment:
Estimate the gas cost for deployment:
```bash
cargo stylus deploy \
  --private-key-path=<PRIVKEY_FILE_PATH> \
  --estimate-gas
```

4. Deploy:
To deploy program, run:
```bash
cargo stylus deploy \
	--no-verify \
	--private-key 0xb6b15c8cb491557369f3c7d2c287b053eb229daa9c22138887752191c9520659 \
	--constructor-args 1
```

5. Mint NFT:
To mint a Squiggle NFT, run:
```
cast send YOUR_CONTRACT_ADDRESS \
	--private-key 0xb6b15c8cb491557369f3c7d2c287b053eb229daa9c22138887752191c9520659 \
	--value 1 \
	--rpc-url http://localhost:8547 "mint()"
```
6. Read Token URI:
To read the Token URI for the freshly minted NFT (Token ID 0), run:
```
cast call YOUR_CONTRACT_ADDRESS \
	--rpc-url http://localhost:8547 "tokenURI(uint256)(string)" 0
```    
