# 🚀 Task 02 – Build a Free Crypto Token on Polygon Amoy Testnet

### 🪙 Project Overview
This project is part of the **Future Interns Blockchain Internship Program**.  
The objective was to create and deploy a **custom ERC-20 token** using Solidity and deploy it for free on the **Polygon Amoy Testnet**.

---

## 🔗 Contract Information
- **Token Name:** MyToken  
- **Symbol:** MTK  
- **Total Supply:** 1000 MTK (1,000 × 10¹⁸ units)  
- **Network:** Polygon Amoy (Chain ID: 80002)  
- **Contract Address:** [`0x47Bb3edd77CFf21A70bC27d049aD3338D86008Ad`](https://amoy.polygonscan.com/address/0x47Bb3edd77CFf21A70bC27d049aD3338D86008Ad)

---

## ⚙️ Tech Stack & Tools Used
- **Language:** Solidity `^0.8.20`  
- **IDE:** [Remix IDE](https://remix.ethereum.org/)  
- **Libraries:** [OpenZeppelin ERC20](https://github.com/OpenZeppelin/openzeppelin-contracts)  
- **Wallet:** [MetaMask](https://metamask.io/)  
- **Network:** Polygon Amoy Testnet  
- **Faucet:** [Polygon Faucet](https://faucet.polygon.technology/)  
- **Explorer:** [Amoy Polygonscan](https://amoy.polygonscan.com/)

---

## 💼 Features Implemented
✅ **ERC-20 Standard** — Full compliance with Ethereum token standards.  
✅ **Ownable Access** — Ownership restricted to the deployer using OpenZeppelin’s `Ownable`.  
✅ **Mint Function** — Owner-only minting functionality.  
✅ **Initial Supply** — 1000 MTK minted to the deployer address upon deployment.  

---


##My explorer link on polygonscan
https://amoy.polygonscan.com/address/0x47Bb3edd77CFf21A70bC27d049aD3338D86008Ac

## 💻 Contract Code (MyToken.sol)
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/// @title MyToken - Simple ERC20 Token for Internship Task
/// @author Suraktim
contract MyToken is ERC20, Ownable {

    constructor(
        string memory name_,
        string memory symbol_,
        uint256 initialSupply
    ) ERC20(name_, symbol_) Ownable(msg.sender) {
        _mint(msg.sender, initialSupply);
    }

    function mint(address to, uint256 amount) external onlyOwner {
        _mint(to, amount);
    }
}

