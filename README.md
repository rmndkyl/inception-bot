# Inception (DAC) Auto Bot

Quantum-Resistant Testnet automation for DAC Inception.

## Features

- ✅ Daily check-in automation
- ✅ Faucet auto-claim
- ✅ Badge auto-claim (30+ badges)
- ✅ Crate opening
- ✅ Task completion
- ✅ Multi-account support
- ✅ Referral system integration
- ✅ Wallet generation
- ✅ Session persistence

## Requirements

| Requirement | Details |
|-------------|---------|
| Node.js | v18+ |
| Network | Internet connection |
| Modal | GRATIS (testnet, faucet) |
| Auth | Email (magic link) or Wallet |

## Installation

```bash
cd inception-bot
npm install
cp .env.example .env
cp accounts.json.example accounts.json
```

## Usage

### Generate wallets
```bash
node index.js --generate 5    # Generate 5 wallets
```

### Interactive mode (first setup)
```bash
node index.js                 # Single account setup
```

### Daily tasks (all accounts)
```bash
node index.js --daily         # Run daily tasks
```

## Account Setup

1. Generate wallets: `node index.js --generate N`
2. Visit https://inception.dachain.io with main account
3. Connect wallet, complete onboarding
4. Copy your referral code from the dashboard
5. Update `refCode` in accounts.json
6. Run `node index.js --daily`

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/auth/email-link/ | POST | Send magic link |
| /api/auth/wallet/ | POST | Wallet auth |
| /api/inception/profile/ | GET | User profile |
| /api/inception/task/ | GET/POST | Tasks |
| /api/inception/faucet/ | POST | Claim faucet |
| /api/inception/badges/catalog/ | GET | Badge list |
| /api/inception/claim-badge/ | POST | Claim badge |
| /api/inception/crate/open/ | POST | Open crate |
| /api/inception/sync/ | POST | Sync activity |
| /api/inception/leaderboard/ | GET | Leaderboard |

## Badges (30+)

- Streak: 3-day, 7-day, 14-day, 21-day, 30-day
- Faucet: 10, 20, 30, 40 claims
- Referral: refer-3, refer-10, refer-25, refer-50
- Activity: tx-3, tx-5, tx-10, tx-25, tx-50
- Social: follow-on-x, join-discord

## Files

```
inception-bot/
├── index.js              # Main entry point
├── src/
│   ├── api.js            # API client (20+ endpoints)
│   ├── auth.js           # Authentication (email + wallet)
│   ├── tasks.js          # Task automation
│   └── logger.js         # Logging
├── accounts.json         # Account data (gitignored)
├── config.json           # Configuration (gitignored)
├── .env                  # Environment variables (gitignored)
└── .gitignore
```

## Creator

LYID — Layer Airdrop ID
