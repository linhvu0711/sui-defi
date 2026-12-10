# Sui Move DeFi

Two DeFi protocols written in Sui Move (2024 edition) to learn the language, built in April 2025. Each folder is its own Move package with tests.

| Package | What it is | Tests |
| --- | --- | --- |
| [`amm`](amm/README.md) | A token swap exchange based on Uniswap V2: create pairs, add and remove liquidity, swap exact-in or exact-out, a 0.3% fee with an optional protocol fee, and price averages over time (TWAP) | 13 |
| [`prize_savings`](prize_savings/README.md) | A no-loss savings pool based on PoolTogether: deposits earn yield, the yield becomes prizes, and each user's chance to win depends on their time-weighted average balance (TWAB) | 5 |

## Running the tests

You need the [Sui CLI](https://docs.sui.io/references/cli).

```bash
cd amm            # or prize_savings
sui move test
```
