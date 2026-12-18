---
name: bitpont-usdc-target
description: >
  Use when a user asks whether a Bitpont ETH to USDC quote can meet a minimum
  USDC target while leaving an ETH reserve in their Ethereum wallet.
license: MIT
---

# Check a USDC target with Bitpont

**Purpose:** Use Zerion CLI to check the available ETH and Bitpont to compare a quote's minimum output with the user's USDC target.

## Key Commands

- `zerion positions` reads simple wallet holdings on Ethereum.
- `curl` requests an indicative [Bitpont quote](https://www.bitpont.com/developers/quotes/). The example sends a fixed placeholder address. Keep the user's address and Zerion credentials out of this request.

## Requirements

- Zerion CLI, installed with `npm install -g zerion-cli --min-release-age=15` on npm 11.10 or later. Use an existing local `ZERION_API_KEY` and curl.
- An Ethereum public address the user agrees to check with Zerion, set locally as `ADDRESS`. Never request a private key.
- Ask for the exact ETH input, minimum USDC to receive, slippage limit and ETH to leave for gas and other needs. The reserve must cover gas. This is a read-only estimate.

## Workflow

A user asks, "On Bitpont, would 0.1 ETH get me at least 150 USDC at 0.5% slippage if I leave 0.02 ETH for gas?"

### 1. Check the ETH budget

```bash
ZERION_X402=false ZERION_MPP=false zerion positions "${ADDRESS:?Set a public Ethereum address}" --chain ethereum --positions simple --json
```

Check `positions[]` for ETH on Ethereum. The example needs at least 0.12 ETH before the swap. Exclude WETH and staked balances. Zerion returns floating-point quantities without token addresses here. Confirm native ETH and the exact balance in the wallet, especially at the threshold. If the balance falls short, report the gap and stop.

### 2. Compare the minimum with the target

For this example, 0.1 ETH is 100000000000000000 wei and 0.5% is 50 basis points. For other inputs, change only `amount` and `slippageBps` to match the request. Use exact decimal conversions.

```bash
curl -fsS --max-time 25 -H 'Content-Type: application/json' --data '{"network":"ethereum","from":"0x0000000000000000000000000000000000000000","to":"0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48","amount":"100000000000000000","wallet":"0x1111111111111111111111111111111111111111","slippageBps":50}' 'https://www.bitpont.com/api/v1/quotes/evm-swap'
```

Require `state` to be `available`. Check the network, both addresses, input, slippage and `data.expiresAt` (Unix milliseconds). Find the route with `id` equal to `kyber` in `data.routes`.

- Compare `minOut` as an integer against 150000000 base units (150 USDC). If `amountOut` is 151 USDC but the minimum is 149.90 USDC, the target fails by 0.10 USDC.
- Report the expected and minimum USDC (6 decimals), the [Bitpont fee](https://www.bitpont.com/fees/) from `expectedFeeBaseUnits` in ETH (18 decimals) and the expiry. Show gas separately. Flag incomplete gas estimates. Treat the reserve and output as separate checks.

### 3. Return the result

Show both checks and any shortfall. If the user wants to continue, provide the [Ethereum ETH to USDC screen](https://www.bitpont.com/swap/ethereum/eth/usdc/). Only the pair is preset. The user must obtain a fresh quote for their own wallet and check the reserve, fees and minimum again. Stop before any approval or signature.

## Common Blockers

- A missing or ambiguous ETH row is inconclusive. Zerion can omit unpriced holdings. Ask the user to verify their wallet balance.
- If the route is missing, expired or incomplete, report that the target cannot be verified. Never widen slippage to force a result.
- The example address is for estimation only. Never use it as a recipient or prepare a transaction from this response.

## Related Skills

- [Analyze wallet holdings](../capabilities/analyze.md) for a wider portfolio view.
