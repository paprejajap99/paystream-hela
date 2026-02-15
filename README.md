# PayStream

**Demo Video:** https://youtu.be/Qjwum-9LZ2c

PayStream is designed so that each deployed smart contract represents the payroll system of a single organization. When the contract is deployed on HeLa Testnet, the wallet that deploys it automatically becomes the contract owner (HR). This owner address is permanently stored on-chain and only that wallet can perform administrative actions such as depositing funds, creating salary streams, pausing payments, and managing the tax vault. This is enforced directly by the smart contract and cannot be bypassed by the frontend.

Because of this architecture, only the deploying wallet acts as HR for that specific deployment. Other wallets can connect as employees, view their real-time earnings, and withdraw their accrued salary, but they cannot perform HR functions. This mirrors real-world payroll systems where each organization controls its own payroll independently. If another organization wants to use PayStream, they can deploy their own contract and become the HR owner of their own payroll instance.

PayStream is a real-time payroll streaming system built on HeLa Testnet. It allows HR to deposit HLUSD into a treasury and create continuous salary streams for employees. Instead of receiving salary once per month, employees earn HLUSD continuously in real time and can withdraw their earnings whenever they choose.

All payroll logic is handled directly by a smart contract. There are no intermediaries. Tax is automatically deducted during withdrawals and stored in a tax vault that can later be claimed by the HR owner.

---

## Tech Stack

**Backend**

- Solidity  
- Hardhat  
- HeLa Testnet  

**Frontend**

- Next.js  
- ethers.js  
- MetaMask  

**Blockchain**

- HeLa Testnet  
- HLUSD native token  

---

## Project Structure

```
backend/contracts
```
Contains the PayStream smart contract responsible for treasury management, salary streaming, withdrawals, and tax handling.

```
backend/scripts
```
Contains the deployment script used to deploy the smart contract.

```
backend/test
```
Contains test files verifying deposits, stream creation, accrual, and withdrawals.

```
frontend/src
```
Contains the Next.js frontend application.

```
frontend/src/app
```
Contains main pages including HR dashboard and employee dashboard.

```
frontend/src/utils
```
Contains helper functions for contract interaction and wallet integration.

```
frontend/src/config
```
Contains deployed contract address configuration.

---

## Environment Variables

Create a `.env` file inside the backend folder:

```
HELA_PRIVATE_KEY=your_private_key_here
HELA_RPC_URL=https://testnet-rpc.helachain.com
```

Use the private key of the wallet that will deploy the contract.

Do not commit the `.env` file.

---

## Installation and Setup

Clone the repository:

```bash
git clone <your-repo-url>
cd KRACKHACK
```

Install backend dependencies:

```bash
cd backend
npm install
```

Compile the contract:

```bash
npx hardhat compile
```

Deploy the contract:

```bash
npx hardhat run scripts/deploy.ts --network helaTestnet
```

Copy the deployed contract address and paste it into:

```
frontend/src/config/contract.js
```

Start the frontend:

```bash
cd ../frontend
npm install
npm run dev
```

Open in browser:

```
http://localhost:3000
```

or

```
http://localhost:8080
```

---

## How It Works

### HR Flow

- Connect MetaMask using deployer wallet  
- Deposit HLUSD into treasury  
- Create salary streams for employees  
- Pause or manage streams  
- Claim collected tax  

### Employee Flow

- Connect MetaMask using employee wallet  
- View real-time salary accrual  
- Withdraw earnings anytime  

All accrual calculations happen on-chain.

---

## Live Deployment

**Live URL**  
https://paystream-hela.vercel.app  

**Network**  
HeLa Testnet  

**Chain ID**  
666888  

**Contract Address**  
PASTE_YOUR_DEPLOYED_CONTRACT_ADDRESS  

---

## Example Transactions

**Deposit Transaction**  
PASTE_DEPOSIT_TX_HASH  

**Create Stream Transaction**  
PASTE_STREAM_TX_HASH  

**Withdraw Transaction**  
PASTE_WITHDRAW_TX_HASH  

---

## Running Tests

From backend folder:

```bash
cd backend
npx hardhat test
```

Tests verify:

- Treasury deposits  
- Stream creation  
- Salary accrual  
- Withdrawals  
- Tax deduction  

---

## Key Features

- Real-time salary streaming  
- Native HLUSD payments  
- Fully on-chain payroll logic  
- Automatic tax deduction  
- Secure smart contract ownership  
- Decentralized payment flow  
- Live frontend integration  

---

## Notes for Judges

This project uses native HLUSD on HeLa Testnet.

The frontend connects directly to the deployed smart contract using ethers.js and MetaMask.

Each contract deployment represents one organization's payroll system. Only the deploying wallet acts as HR, while employees interact using their own wallets.

All logic and state are managed on-chain.
