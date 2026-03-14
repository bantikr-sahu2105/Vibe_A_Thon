# DeFi Portfolio AI Agent

An AI-powered Web3 application that analyzes a user's crypto wallet, evaluates their DeFi portfolio, calculates risk levels, and suggests better yield farming opportunities.

This project helps users make smarter decentralized finance (DeFi) investment decisions by analyzing wallet holdings and comparing them with current yield opportunities across DeFi protocols.

---

## 🚀 Features

### Wallet Connection
- Connect wallet using MetaMask
- Fetch wallet address securely

### Portfolio Analysis
- Detect tokens in a wallet
- Display balances of crypto assets
- Show portfolio distribution

### Risk Analysis
- Analyze asset concentration
- Provide risk level:
  - Low
  - Medium
  - High

### Yield Opportunity Detection
- Fetch best yield pools from DeFi APIs
- Compare APY across protocols

### AI Strategy Suggestions
The system generates recommendations such as:

- Diversifying portfolio assets
- Lending tokens on DeFi protocols
- Providing liquidity in high-yield pools
- Bridging assets to lower-fee networks

---

## 🧠 How It Works

1. User connects their crypto wallet.
2. The frontend retrieves the wallet address.
3. The backend fetches token balances from blockchain APIs.
4. The backend analyzes the portfolio distribution.
5. Risk level is calculated.
6. DeFi yield pools are fetched from external APIs.
7. AI recommendations are generated.
8. Results are displayed on the dashboard.

---

## 🏗️ Project Architecture

```
User Wallet
     │
     ▼
React Frontend
     │
     ▼
FastAPI Backend
     │
     ├── Wallet Portfolio Scanner
     ├── Risk Analyzer
     ├── Yield Opportunity Finder
     └── AI Recommendation Engine
     │
     ▼
External APIs
```

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Ethers.js
- Axios
- CSS

### Backend
- Python
- FastAPI
- Requests

### Blockchain & Web3
- Ethereum
- MetaMask
- Ethers.js

### APIs Used
- Ethplorer API (wallet token data)
- DeFiLlama API (yield farming pools)

---

## 📂 Project Structure

```
DeFi-Portfolio-AI-Agent/

frontend/
│
├── src/
│   ├── components/
│   │   ├── WalletConnect.jsx
│   │   ├── Portfolio.jsx
│   │   ├── Suggestions.jsx
│   │   ├── RiskDisplay.jsx
│   │   └── YieldPools.jsx
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css

backend/
│
├── app.py
├── portfolio.py
├── yields.py
├── risk.py
├── ai_agent.py
└── requirements.txt
```

