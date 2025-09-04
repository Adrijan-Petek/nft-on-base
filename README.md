# 🎨 MyNFT on Base

A simple ERC721 NFT collection deployed on the [Base Network](https://base.org).

---

## 📌 Features
- ERC721 Standard (unique NFTs)
- Metadata stored via tokenURI (IPFS/Arweave links)
- Minting restricted to contract owner
- Deployed on **Base Sepolia Testnet** or **Base Mainnet**

---

## 🛠️ How to Deploy (Using Remix)

1. Open [Remix IDE](https://remix.ethereum.org).
2. Create a new file `MyNFT.sol` and paste in the contract code.
3. Import OpenZeppelin:
   ```solidity
   import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
   import "@openzeppelin/contracts/access/Ownable.sol";
   ```
4. Compile with Solidity `^0.8.20`.
5. Go to **Deploy & Run**:
   - Select **Injected Web3**.
   - Connect MetaMask.
   - Choose **Base Sepolia** or **Base Mainnet**.
6. Deploy contract.

---

## 🌐 Add Base to MetaMask

### Base Mainnet
- **Network Name**: Base Mainnet  
- **RPC URL**: `https://mainnet.base.org`  
- **Chain ID**: `8453`  
- **Currency Symbol**: ETH  
- **Block Explorer**: [https://basescan.org](https://basescan.org)  

### Base Sepolia (Testnet)
- **Network Name**: Base Sepolia  
- **RPC URL**: `https://sepolia.base.org`  
- **Chain ID**: `84532`  
- **Currency Symbol**: ETH  
- **Block Explorer**: [https://sepolia.basescan.org](https://sepolia.basescan.org)  

---

## 🎨 Mint Your NFT
- Call the `mint(address to, string memory tokenURI)` function.
- Example:  
  - `to = your wallet address`  
  - `tokenURI = "ipfs://Qm.../metadata.json"`  

👉 You can use the included **sample image** in `assets/nft-sample.png` and upload it to IPFS (via [Pinata](https://pinata.cloud) or [NFT.Storage](https://nft.storage)).

Example metadata (`metadata.json`):
```json
{
  "name": "My First NFT",
  "description": "A cool NFT on Base!",
  "image": "ipfs://Qm.../nft-sample.png"
}
```

---

## 🖼️ Visuals

![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Base](https://img.shields.io/badge/Base%20Network-0052FF?style=for-the-badge&logo=coinbase&logoColor=white)
![MetaMask](https://img.shields.io/badge/MetaMask-F6851B?style=for-the-badge&logo=metamask&logoColor=white)

---

## ⚡ Example Workflow
1. Deploy `MyNFT` contract.
2. Upload image + metadata to IPFS.
3. Call `mint()` with your address + tokenURI.
4. View NFT in MetaMask or marketplaces that support Base.

---

## 📜 License
MIT License © 2025
