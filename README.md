
# Foundry FundMe

A clean decentralized crowdfunding contract.
This repository demonstrates how to **build, test, deploy, and interact** with Ethereum smart contracts using the Foundry toolchain.

---

## 🧠 Overview

The **FundMe** smart contract allows:

* Anyone to **fund** the contract with ETH
* The owner to **withdraw** the accumulated funds
* Tracking of each funder’s contributions

This project is perfect for learning:

* Solidity fundamentals
* Foundry workflow (Forge, Cast, Anvil)
* Writing Solidity-based tests
* Deploying to local and public networks
* Gas optimization & best practices

---

## ✨ Features

* 💰 Accepts ETH from funders
* 🧾 Keeps track of funders & amounts
* 🔐 Owner-only withdraw
* 🛠 Fully built using **Foundry**
* 🧪 Comprehensive Solidity test suite
* 🚀 Deployment scripts included
* ⚡ Gas snapshot support

---

## 📁 Project Structure

```
📦 foundry_FundMe
 ┣ 📂 lib/                  # External dependencies
 ┣ 📂 script/               # Deployment & interaction scripts
 ┣ 📂 src/                  # Solidity contracts
 ┣ 📂 test/                 # Foundry tests
 ┣ 📜 .gas-snapshot         # Gas usage data
 ┣ 📜 foundry.toml          # Foundry config
 ┣ 📜 Makefile
 ┗ 📜 README.md
```

---

## 🛠 Getting Started

### 1️⃣ Install Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### 2️⃣ Clone the Repo

```bash
git clone https://github.com/RyanSumithra/foundry_FundMe.git
cd foundry_FundMe
```

### 3️⃣ Install Dependencies

```bash
forge install
```

### 4️⃣ Build the Project

```bash
forge build
```

---

## 🧪 Running Tests

Run all tests:

```bash
forge test
```

Run with detailed logs:

```bash
forge test -vvv
```

Forked tests (optional):

```bash
forge test --fork-url $RPC_URL
```

---

## 🚀 Deployment

### 📌 Local Deployment (Anvil)

Start a local blockchain:

```bash
anvil
```

Deploy:

```bash
forge script script/DeployFundMe.s.sol --broadcast
```

---

### 🌐 Testnet/Mainnet Deployment

Copy `.env` template:

```bash
cp .env.example .env
```

Fill in:

```
PRIVATE_KEY=<your_private_key>
RPC_URL=<alchemy_or_infura_rpc_url>
ETHERSCAN_API_KEY=<optional>
```

Deploy:

```bash
forge script script/DeployFundMe.s.sol \
  --rpc-url $RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast \
  --verify
```

---

## 📱 Interacting With the Contract

### Fund the contract

```bash
cast send <FUNDME_ADDRESS> "fund()" --value 0.1ether \
  --private-key $PRIVATE_KEY --rpc-url $RPC_URL
```

### Withdraw funds (owner only)

```bash
cast send <FUNDME_ADDRESS> "withdraw()" \
  --private-key $PRIVATE_KEY --rpc-url $RPC_URL
```

---

## 🤝 Contributing

Contributions are welcome!
Open an issue or submit a PR to improve functionality, tests, or documentation.

---

## 📝 License

This project is open source and available under the **MIT License**.

---



