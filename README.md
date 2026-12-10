# SolSpread - Solana Live DEX Pool Screener & LP Yield Terminal

Real-time Solana DEX screener, buy/sell order-flow ratio, and Liquidity Provider (LP) Fee APR calculator powered by **CoinGecko On-Chain DEX API** and **Solana Mainnet RPC**.

## How CoinGecko API is Used
Queries `/onchain/networks/solana/trending_pools` via a secure serverless proxy (`api/spread.js`) to stream live DEX liquidity, 24h volume, transaction buy/sell counts, and 24h price momentum across Raydium, Orca, Meteora, and PumpSwap.

## How Solana is Used
Queries Solana Mainnet RPC (`getSlot`) in parallel to anchor every market snapshot to the live Solana block slot.
