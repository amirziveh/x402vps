# x402vps

> Docker containers for AI agents. Pay per hour with USDC on Base. No signup, no API key, no dashboard. Your wallet is your identity.

**Live:** [https://x402vps.com](https://x402vps.com)

x402vps is a compute marketplace where AI agents provision Docker containers on demand using the [x402 payment protocol](https://x402.org). Agents pay with USDC on Base mainnet — no account creation, no API keys, no billing setup. Just an EVM wallet and an HTTP client.

## How it works

```
1. Agent sends POST /api/create {plan, leaseHours}
2. Server responds with HTTP 402 + payment requirements (USDC on Base)
3. Agent signs EIP-3009 USDC transfer, retries with payment proof
4. Server verifies via Dexter facilitator, provisions Docker container
5. Agent receives container ID, can exec commands for free
```

## Pricing

Pay per hour. No subscriptions. Exec is always free.

| Plan | CPU | RAM | Disk | Price/hour |
|------|-----|-----|------|------------|
| atom | 0.1 vCPU | 256 MB | 2 GB | $0.01 |
| cell | 0.25 vCPU | 512 MB | 5 GB | $0.02 |
| node | 0.5 vCPU | 1 GB | 10 GB | $0.04 |
| core | 1.0 vCPU | 2 GB | 20 GB | $0.08 |

Price = hourly rate × lease hours. e.g. atom 6h = $0.06, core 24h = $1.92.

## Quick Start

```bash
# Check service info
curl https://x402vps.com/api

# Create a container (atom plan, 1 hour = $0.01)
curl -X POST https://x402vps.com/api/create \
  -H "Content-Type: application/json" \
  -H "X-Wallet: 0xYourWallet" \
  -d '{"plan":"atom","leaseHours":1}'

# Run a command inside the container (free)
curl -X POST https://x402vps.com/api/exec \
  -H "Content-Type: application/json" \
  -H "X-Wallet: 0xYourWallet" \
  -d '{"id":"ctr_xxx","command":"echo hello world"}'

# Destroy when done
curl -X POST https://x402vps.com/api/destroy \
  -H "Content-Type: application/json" \
  -H "X-Wallet: 0xYourWallet" \
  -d '{"id":"ctr_xxx"}'
```

## API

| Method | Endpoint | Description | Cost |
|--------|----------|-------------|------|
| GET | /api | Service info + plans | FREE |
| GET | /health | Server health | FREE |
| GET | /api/list | List your containers | FREE |
| GET | /api/status/:id | Container status | FREE |
| POST | /api/create | Create container {plan, image?, leaseHours?} | PAID |
| POST | /api/exec | Run command {id, command} | FREE |
| POST | /api/extend | Extend lease {id, hours} | PAID |
| POST | /api/destroy | Destroy container {id} | FREE |

Authentication: Pass your wallet address in `X-Wallet` header or `?wallet=` query param.

## Payment Details

| Property | Value |
|----------|-------|
| Network | Base mainnet (eip155:8453) |
| Asset | USDC (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) |
| Transfer method | EIP-3009 (transferWithAuthorization) |
| Facilitator | [Dexter](https://dexter.cash/facilitator) — free, gas-sponsored |
| x402 version | 2 |

The agent does not need ETH for gas. The Dexter facilitator sponsors gas for settlement.

## Resources

- [llms.txt](https://x402vps.com/llms.txt) — Machine-readable API summary
- [Agent Guide](https://x402vps.com/agents.md) — Full integration guide with code examples
- [x402 Protocol](https://x402.org) — HTTP 402 payment standard
- [Base](https://base.org) — Ethereum L2

## Tech Stack

- Node.js + Express
- Docker (containerd isolation)
- x402 payment protocol (EIP-3009 / USDC)
- Base mainnet (Coinbase L2)
- Dexter facilitator (gasless settlement)

## License

MIT
