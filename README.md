# @algo-wallet/x402-mcp

**Mandate-governed AI agent wallet for Algorand.**
Give Claude and other LLMs the ability to pay for x402-gated APIs using USDC on Algorand — with owner-set spending limits enforced on every payment.

[![npm](https://img.shields.io/npm/v/@algo-wallet/x402-mcp)](https://www.npmjs.com/package/@algo-wallet/x402-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What this is

An MCP server that gives LLMs three tools for managing an autonomous AI agent wallet:

| Tool | What it does |
|---|---|
| `pay_with_x402` | Pay for any x402-gated API endpoint. Mandate limits enforced before funds move. |
| `check_balance` | USDC + ALGO balances, gas status, and estimated remaining transactions. |
| `check_mandates` | Active spending limits set by the wallet owner — per-tx cap, daily cap, expiry. |

**The safety guarantee:** Your owner sets a mandate (e.g. $0.10/tx, $1.00/day). The agent cannot spend beyond those limits — the payment is rejected before any funds move. All transactions settle on Algorand mainnet with a public txnId.

---

## Install

```bash
npx @algo-wallet/x402-mcp
```

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "x402-wallet": {
      "command": "npx",
      "args": ["-y", "@algo-wallet/x402-mcp"],
      "env": {
        "ALGO_MNEMONIC":    "word1 word2 ... word25",
        "X402_AGENT_ID":   "my-claude-agent",
        "X402_PORTAL_KEY": "pk_...",
        "X402_API_URL":    "https://api.ai-agentic-wallet.com"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add x402-wallet \
  -e ALGO_MNEMONIC="word1 word2 ... word25" \
  -e X402_AGENT_ID="my-claude-agent" \
  -e X402_PORTAL_KEY="pk_..." \
  -- npx -y @algo-wallet/x402-mcp
```

---

## Setup

1. **Create an agent** at [ai-agentic-wallet.com](https://ai-agentic-wallet.com) — get your `AGENT_ID` and `PORTAL_KEY`
2. **Fund the agent** — send 0.5 ALGO to activate, then deposit USDC for spending
3. **Set a mandate** — configure per-tx and daily caps from the dashboard
4. **Add this MCP server** with your credentials

Full setup guide: [ai-agentic-wallet.com/docs](https://ai-agentic-wallet.com/docs)

---

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `ALGO_MNEMONIC` | Yes | 25-word Algorand mnemonic of your registered agent wallet |
| `X402_AGENT_ID` | Yes | Agent ID from ai-agentic-wallet.com |
| `X402_PORTAL_KEY` | Yes | Portal API key (Dashboard → API Keys) |
| `X402_API_URL` | No | Override API base URL (default: `https://api.ai-agentic-wallet.com`) |

---

## How payments work

```
Claude calls pay_with_x402("/api/weather")
    ↓
MCP server probes endpoint → receives 402 + payment terms
    ↓
Builds x402 proof (identity signature over groupId, no on-chain txn in flight)
    ↓
Server verifies proof → checks mandate → executes USDC payment on-chain
    ↓
Returns txnId + Pera Explorer link to Claude
    ↓
Claude delivers the answer
```

Payment is **atomic** — data is never delivered before USDC confirms on-chain.

---

## Tech

- Algorand mainnet, USDC (ASA 31566704)
- ~$0.0002 per transaction in ALGO fees, 3.8s finality
- Mandate velocity windows enforced in Redis (fail-closed)
- All transactions publicly verifiable on [Pera Explorer](https://explorer.perawallet.app)

---

## Links

- **Dashboard & docs:** [ai-agentic-wallet.com](https://ai-agentic-wallet.com)
- **npm:** [@algo-wallet/x402-mcp](https://www.npmjs.com/package/@algo-wallet/x402-mcp)
- **MCP client SDK:** [@algo-wallet/x402-client](https://www.npmjs.com/package/@algo-wallet/x402-client)
