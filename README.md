# Dots and Boxes: An FHE-Powered Game of Strategy 🎲

Dots and Boxes is a thrilling tabletop game that challenges players to connect the dots on a grid while strategically earning encrypted rewards. At the heart of this innovative game lies **Zama's Fully Homomorphic Encryption (FHE) technology**, which enables a unique gameplay experience infused with security and intrigue.

## The Problem Statement

Traditional tabletop games often rely on trust and transparency, leaving room for manipulation or unfair advantages. Players need a way to earn rewards that are not disclosed until the game's conclusion, creating suspense and increasing engagement. Furthermore, the complexity of scoring systems can lead to disputes and dissatisfaction among players.

## The FHE Solution

By harnessing the power of Zama's Fully Homomorphic Encryption, Dots and Boxes introduces a new layer of strategy and excitement. With FHE, reward scores for specific grid sections remain encrypted throughout the game, only to be revealed at the end. This ensures that players cannot manipulate the scoring system during gameplay, as the calculations are securely handled without revealing the underlying data. It's implemented using Zama's open-source libraries, specifically the **Concrete** framework, enabling seamless encryption and decryption processes. 

This innovative approach not only enhances the mystery of the game but also allows for dynamic and secure scoring, giving players a chance to recover from a disadvantage and turn the tide at the last moment.

## Key Features

- **Encrypted Reward Scores:** Gain rewards that remain confidential until the game concludes, adding suspense and strategy.
- **Homomorphic Score Calculation:** Utilize Zama’s FHE technology to compute scores securely during gameplay, ensuring integrity and trust.
- **Dynamic Gameplay:** Allows players on the losing side to still have a chance for victory, making it more engaging and unpredictable.
- **Hand-Drawn Aesthetics:** A charming and artistic design that resonates with a schoolyard theme, appealing to all ages.

## Technology Stack

- **Zama FHE SDK:** The primary component for enabling confidential computing.
- **Concrete:** For implementing FHE encryption in gameplay mechanics.
- **Node.js:** Backend JavaScript runtime for handling game logic.
- **Hardhat/Foundry:** For blockchain interactions and smart contract management.
- **Solidity:** Smart contract development for game mechanics and reward handling.

## Directory Structure

This project follows a simple directory structure to keep everything organized:

```
DotsAndBoxes_FHE/
�?├── contracts/
�?  ├── DotsAndBoxes.sol
�?├── src/
�?  ├── gameLogic.js
�?  └── main.js
�?├── tests/
�?  ├── gameLogic.test.js
�?├── package.json
└── README.md
```

## Installation Guide

To set up Dots and Boxes on your local machine, follow these steps:

1. Ensure you have **Node.js** installed.
2. Navigate to the project's root directory (e.g., `DotsAndBoxes_FHE`).
3. Run the following command to install the necessary dependencies, including Zama's FHE libraries:

   ```bash
   npm install
   ```

> **Note:** Do not use `git clone` or any URLs to fetch this project. The project must be downloaded manually and placed in the correct directory structure.

## Build & Run Guide

Once you have installed the dependencies, you can compile and test the project with the following commands:

1. **Compile the smart contracts:**

   ```bash
   npx hardhat compile
   ```

2. **Run the tests to ensure everything works correctly:**

   ```bash
   npx hardhat test
   ```

3. **Start the game application:**

   ```bash
   node src/main.js
   ```

## Example Gameplay Code

Here’s a brief snippet that demonstrates the core scoring function using Zama's FHE technology:

```javascript
// Import necessary libraries
const { encryptScore, decryptScore } = require('zama-fhe-sdk');

// Function to calculate encrypted scores
function calculateScores(playerMoves) {
    let encryptedScores = playerMoves.map(move => encryptScore(move.score));
    // Securely calculate total score using homomorphic encryption
    let totalEncryptedScore = encryptedScores.reduce((acc, score) => acc + score);
    
    return totalEncryptedScore;
}
```

This snippet highlights the core feature: calculating scores while keeping player data confidential and secure.

## Acknowledgements

### Powered by Zama

We extend our gratitude to the Zama team for their pioneering work in Fully Homomorphic Encryption and their dedication to open-source tools. Their innovative technology makes it possible to build confidential blockchain applications that can transform the way games and many other applications are developed.

---

Dive into the world of Dots and Boxes and experience the fusion of classic gaming with cutting-edge technology! Join friends and family for a game where strategy and surprises await at every turn! 🎉