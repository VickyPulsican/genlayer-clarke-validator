# 1. Requirements

## Server

| | Recommended (official) |
|---|---|
| CPU | 8 cores, **AMD64 only** |
| RAM | 16 GB (+ swap) |
| Disk | 128 GB **SSD/NVMe** |
| Network | 100 Mbps |
| OS | 64-bit Linux (this guide: Ubuntu 24.04) |
| GPU | Not needed (unless you run an LLM locally) |

## Software

```bash
apt update
apt install -y musl python3 tmux curl wget
docker --version && docker compose version   # install Docker if missing
```

`cosign` (to verify the release signature):

```bash
curl -LO https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
install -m 755 cosign-linux-amd64 /usr/local/bin/cosign && rm cosign-linux-amd64
cosign version
```

Node.js 22 + GenLayer CLI (on the machine where you create the wallet):

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
apt install -y nodejs
npm install -g genlayer@latest
genlayer --version
```

## Keys and tokens

| What | Where | Used for |
|---|---|---|
| **Conduit API key** | Conduit → Nodes → Create API key | Node ↔ GenLayer chain (RPC/WebSocket) |
| **LLM key** | Pearl key from the GenLayer team (ask Deckard), optional own key (e.g. Gemini) as fallback | Validating AI transactions |
| **Testnet GEN** | 42,000 self-stake from the team (ask Deckard) + a little for gas | Stake + transaction fees |
| **age key pair** | Generated on your server | Receiving the encrypted LLM key |

> The public faucet requires the wallet to hold some ETH on mainnet. A fresh wallet usually can't use it — ask the team for gas with your stake request.

## Portal

1. Create an account on the GenLayer Portal and fill the validator form.
2. Create a Telegram group, add the Deckard bot, and link it with `/bind <code>` from the portal.

Next: [Wallet & stake →](02-wallet.md)
