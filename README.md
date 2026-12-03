# Blockchain Reward System

A decentralized reward distribution application that enables users to send ERC-20 reward tokens (RWT) from one MetaMask wallet to another using the Ethereum Sepolia test network.

## Overview

The Blockchain Reward System demonstrates peer-to-peer digital reward distribution using blockchain technology. Users can connect their MetaMask wallets and transfer selected RWT reward amounts to another wallet holder through a web-based interface.

The application integrates an ERC-20 smart contract with a Node.js backend to process and verify blockchain transactions.

## Features

- **MetaMask Integration:** Connect and interact with Ethereum wallets.
- **Peer-to-Peer Rewards:** Send RWT tokens from one wallet holder to another.
- **Recipient Selection:** Select the intended recipient wallet.
- **Custom Reward Amount:** Specify the number of RWT tokens to transfer.
- **ERC-20 Token:** Uses RWT as the reward token.
- **Blockchain Transactions:** Executes transfers on the Ethereum Sepolia testnet.
- **Transaction Confirmation:** Waits for blockchain confirmation before reporting success.
- **Backend Integration:** Processes reward transfers using Node.js, Express, and Ethers.js.

## Technologies Used

| Technology | Purpose |
|---|---|
| Solidity / ERC-20 | Reward token smart contract |
| Ethereum Sepolia | Blockchain network |
| MetaMask | Wallet integration |
| Node.js | Backend runtime |
| Express.js | Backend API |
| Ethers.js | Blockchain interaction |
| HTML, CSS, JavaScript | Frontend |
| Git & GitHub | Version control |

## Project Structure

```text
blockchain-reward-system/
│
├── backend/
│   ├── index.js
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .gitignore
│
├── index.html
├── README.md
└── .gitignore
```

## How It Works

1. Users access the reward application through the web interface.
2. MetaMask provides access to Ethereum wallet accounts.
3. The sender selects the recipient's wallet.
4. The sender enters the desired RWT reward amount.
5. The backend interacts with the deployed ERC-20 smart contract.
6. The RWT tokens are transferred to the recipient's wallet.
7. The transaction is confirmed on the Ethereum Sepolia blockchain.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Yashasgatty9/blockchain-reward-system.git
cd blockchain-reward-system
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the backend directory:

```env
RPC_URL=YOUR_SEPOLIA_RPC_URL
PRIVATE_KEY=YOUR_WALLET_PRIVATE_KEY
CONTRACT_ADDRESS=YOUR_DEPLOYED_TOKEN_CONTRACT_ADDRESS
```

Never upload your private key or `.env` file to GitHub.

### 4. Start the backend

```bash
node server.js
```

### 5. Launch the application

Open `index.html` in your browser and connect MetaMask using an Ethereum Sepolia account.

## Network Details

- **Blockchain:** Ethereum
- **Network:** Sepolia Testnet
- **Token Name:** RWT
- **Token Standard:** ERC-20
- **Wallet:** MetaMask

## Future Enhancements

- User authentication and individual reward profiles.
- Reward history and transaction tracking.
- Automated reward allocation based on user activities.
- Enhanced transaction analytics.
- Deployment to a production blockchain network.

## Author

**Yashas Gatty**

GitHub: [@Yashasgatty9](https://github.com/Yashasgatty9)

---

*Developed as a blockchain technology project exploring decentralized token transfers and MetaMask wallet integration.*
