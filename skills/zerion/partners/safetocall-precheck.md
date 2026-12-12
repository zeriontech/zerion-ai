---
name: safetocall-precheck
description: >
  Check a token or contract with SafeToCall before Zerion CLI swaps into it, sends to it,
  or a human adds it to an agent policy allowlist: did its code change recently, is a change
  queued and when can it execute, and who can change it. On stop the zerion command is not
  run; on caution the user decides. Uses a free hosted endpoint, with no package to install.
license: MIT
---

# SafeToCall Pre-Send Check

**Purpose:** Before Zerion CLI swaps into a token, sends to a contract, or keeps trading through an allowlisted contract, ask SafeToCall what is known about that contract (a recent code change, a queued change and when it can execute, who can change it) and run the `zerion` command only when the answer allows it.

## When to use
- "Check this token before you buy it"
- "Has this contract changed since we allowlisted it?"
- "Review the allowlist of my agent policy"
- Before `zerion swap` into a token the user gave by contract address
- Before `zerion send` to a contract address
- Before a human runs `zerion agent create-policy --allowlist ...`

## Key Commands
- `zerion chains` — the EVM `chainId` for a Zerion chain name
- `zerion swap <chain> <amount> <from-token> <to-token> --quote` — price the swap without executing it
- `zerion swap <chain> <amount> <from-token> <to-token> --wallet <name>` — execute the swap
- `zerion send <token> <amount> --to <address> --chain <chain> --wallet <name>` — transfer
- `zerion agent show-policy <id>` — read a policy, including `config.allowed_addresses`
- SafeToCall MCP: `check_contract_before_send(chain_id, address)` — returns `verdict` (`no_flags_found` / `caution` / `stop`), `reason` and `not_checked[]`

## Requirements
- Zerion CLI: `npm install -g zerion-cli`
- Zerion API key: `export ZERION_API_KEY="zk_..."`
- [SafeToCall hosted MCP](https://safetocall.xyz/mcp) connected (streamable HTTP; free, no account or key), **or** `curl` and `jq` for the plain HTTP call in step 2
- No SafeToCall package is installed, so there is no dependency to apply a release-age cooldown to
- Supported chains: Ethereum (1), Base (8453), Arbitrum (42161), Optimism (10), Polygon (137), BNB Smart Chain (56)

## Workflow

### 1. Get the chain id and the contract address

```bash
# chainId (decimal) for the chain you are about to trade on
zerion chains | jq '.chains[] | select(.id == "base") | {id, chainId}'
```

The check needs a contract address:

- **Swap:** the address of the token you are buying. Use the address the user gave. If the user gave only a symbol, ask for the contract address; do not guess one.
- **Send:** the `--to` address, when it is a contract.
- **Allowlist:** every address in the policy (step 4).

### 2. Ask SafeToCall

With the MCP server connected, call `check_contract_before_send` with `chain_id` and `address`.

Without an MCP client, the same tool answers a plain HTTP call:

```bash
curl -s -X POST https://safetocall.xyz/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_contract_before_send","arguments":{"chain_id":8453,"address":"0xTOKEN"}}}' \
  | jq -r '.result.content[0].text' \
  | jq '{verdict, reason, complete, not_checked}'
```

An answer with `"complete": false` is still running: wait a few seconds and send the same call again. The running check is reused.

### 3. Decide, then trade

| Answer | What the agent does |
|---|---|
| `stop` | Does **not** run the `zerion` command. Tells the user the `reason`. |
| `caution` | Shows the `reason` and asks the user. Runs the command only if the user confirms. |
| `no_flags_found` | Continues. No listed check raised a warning; this is not an audit, so pass `not_checked` on to the user when the amount is large. |
| No answer, an error, an unsupported chain, or still `"complete": false` after a retry | Treats it as **no verdict**. Asks the user; does not continue on its own. |

```bash
# Only after the check allows it: price first, then execute
zerion swap base 50 USDC 0xTOKEN --quote
zerion swap base 50 USDC 0xTOKEN --wallet <name>

# A transfer to a contract that passed the check
zerion send USDC 10 --to 0xCONTRACT --chain base --wallet <name>
```

**How these two tools work together:** Zerion CLI quotes, prices and executes the trade, and its policies decide which addresses an agent token may touch. SafeToCall reads the contract behind an address at the current block: whether its code changed recently, whether a change is queued and when it can execute, and who can change it. On Ethereum, Base and Arbitrum it also simulates a buy and a sell of a token.

### 4. Review a policy allowlist

An allowlist rule matches the `to` address of a transaction. The address stays the same when the code behind it is upgraded, so an entry that was reviewed once can point at different code later.

```bash
# List the allowlisted addresses of a policy
zerion agent show-policy <id> | jq -r '.policy.config.allowed_addresses[]?'
```

Run step 2 for each address on each chain the policy allows, then report:

- every address that returns `stop`
- every `caution` whose `reason` names a recent code change or a queued change, with the time the change can execute
- every address that could not be checked

Do not change the policy yourself: `zerion agent create-policy` and `zerion agent delete-policy` are manual commands that a human runs. Give the user the list and let them decide. Repeat the review before large trades and after any upgrade announcement from an allowlisted protocol.

## Common Blockers
- **Rate limit:** the free endpoint allows 10 checks per minute and 30 per day per IP. Space out an allowlist review; per-call paid access is described at [safetocall.xyz/docs](https://safetocall.xyz/docs).
- **Only a symbol:** two tokens can share a symbol. Ask for the contract address instead of resolving one yourself.
- **Unsupported chain:** Solana and chains outside the six above are not covered. Say so; a missing answer is not a pass.
- **Sell simulation coverage:** the buy and sell simulation runs on Ethereum, Base and Arbitrum. On Optimism, Polygon and BNB Smart Chain the answer still covers code changes, queued changes and who can change the contract, and lists the simulation under `not_checked`.
- **Not an audit:** the check does not cover business logic, phishing front-ends or the keys behind an admin. Read `not_checked`.
- **Web-app signing route:** a read-only wallet or a review threshold hands the transaction to app.zerion.io for the user's signature. Run the check before you generate the signing link, and put the verdict and reason in the same message as the link.

## Related Skills
- **capabilities/trading.md** — `swap`, `send`, `--quote` and the signing routes
- **capabilities/agent-management.md** — agent tokens and policies, including `--allowlist`
- **capabilities/analyze.md** — wallet context before a trade

Measured results of the check, with its misses: [safetocall.xyz/accuracy](https://safetocall.xyz/accuracy).
