# ☕ Buy Me A Coffee (Blockchain Edition)

A minimalist Web3 landing page that allows supporters to fund creators with ETH using the **Sepolia Testnet**. This project demonstrates how to interface a modern frontend with smart contracts using the **viem** library.

## Features

* **Wallet Connection**: Integrates with MetaMask.
* **Smart Contract Interaction**: Uses `viem` to simulate and execute `fund` transactions.
* **Network Validation**: Automatically checks if the user is on the **Sepolia** network.

## Tech Stack

* **Frontend**: Vanilla HTML5 / CSS3
* **Blockchain Library**: [viem](https://viem.sh/)
* **Network**: Ethereum Sepolia Testnet
* **Provider**: Window Ethereum Object (MetaMask)

## 📁 Project Structure

```text
buy-me-coffee/
├── index.html        # Main landing page structure
├── style.css         # UI styling
├── app.js            # Frontend logic & blockchain interaction
├── constants.js      # Contract ABI and deployed address
└── README.md         # Project documentation

```

## How It Works

1. **Connect**: Users click "Connect Wallet" to authorize the site.
2. **Input**: The user enters an amount of ETH they wish to donate.
3. **Fund**:
* The app validates the network (must be Sepolia).
* The `publicClient` simulates the contract call to ensure success.
* The `walletClient` prompts the user to sign the transaction.

4. **Confirm**: A transaction hash is generated and displayed to the user.

## How It Looks

<img width="1864" height="983" alt="image" src="https://github.com/user-attachments/assets/2c6d7ea5-6888-49ad-95bc-4b579d61c4c7" />
