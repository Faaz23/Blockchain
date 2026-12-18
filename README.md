# Crypto World | Cryptocurrency data tools

A browser-based learning project exploring cryptocurrency data and third-party REST API integration.

## Tools

| Page | Purpose |
| --- | --- |
| `converter.html` | Cryptocurrency conversion using CoinGecko data |
| `finder.html` | Search for cryptocurrency information |
| `gas.html` | Ethereum gas fee tracker, using Etherscan's API |

## Technology

HTML · CSS · JavaScript · CoinGecko API · Etherscan API

## Explore locally

```bash
git clone https://github.com/Faaz23/Blockchain.git
cd Blockchain
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). Python is just a suggested static file server. Internet access is needed for API calls.

## Project status

This is an early API integration frontend, not a wallet, exchange or trading platform. API endpoints and rate limits may have changed since the project was written. The old gas-tracker page contains an inline API credential that needs revocation/rotation and a server-side replacement before use. No real financial transactions occur in this project. Market data should not be relied on for financial decisions.

Retained as a portfolio learning milestone.
