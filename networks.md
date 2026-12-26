# Networks

CERTEN carries payments on five test networks and on no mainnet. This page is the list; where another page names more, this one is right.

## Served

| Network | Chain id | How the account checks a payment |
|---|---|---|
| Ethereum Sepolia | 11155111 | the contract verifies a zero-knowledge proof |
| Base Sepolia | 84532 | the same |
| Arbitrum Sepolia | 421614 | the same |
| Telcoin Adiri | 2017 | the same |
| Midnight Preview | 6436001 | four attestors check the proof, three must sign |

Our API refuses an intent for any other network by name, before anything is signed.

## Not served

Our repositories hold contracts, handlers or settings for the networks below, from earlier work. None of it carries a payment, and accounts made there cannot be used. Send nothing to them.
All are on the roadmap, without a date. The order depends on what a network's contracts can check by themselves.

| Network | What is missing |
|---|---|
| Optimism Sepolia, Polygon Amoy, BNB Smart Chain testnet, Moonbase Alpha, Hedera testnet | our contracts have to be deployed and the light clients there kept up to date; no new code is expected |
| TRON Shasta | the same contracts, with TRON's own build, addresses and transactions; not tried |
| Solana, NEAR, Aptos, Sui | a light client and an account in the network's own language. These networks can check our present proofs (curve BN254), so they come first |
| Cardano, TON | the same, and proofs on another curve (BLS12-381), so they come after |

Cosmos networks, Avalanche and other names that appear on older pages were plans or code without a deployment. They are not on this list.
