# CSVote – Backend

CSVote is a blockchain-based e-voting system for department elections, built as my final-year project at Tai Solarin Federal University of Education. Votes are recorded on the Solana blockchain, so results are transparent and cannot be changed once cast.

This repository contains the **Node.js backend**. It handles voter authentication with matriculation numbers, keeps an off-chain record of votes, and submits each vote to the Solana smart contract, so voters never interact with the blockchain directly.

## Related repositories
- Frontend (React): [link]
- Smart contract (Rust, Anchor): [link]

## Tech stack
- Node.js
- Express, MongoDB
- Solana web3.js / Anchor client

## Getting started
```bash
git clone https://github.com/Edcology/evoting-backend.git
cd evoting-backend
npm install
npm start
```
Create a `.env` file with the required settings (see `.env.example`), such as the database connection, the Solana RPC URL and the program ID.

## Testing
The system was tested in a mock department election.

## Author
Gbolahan Edward Awofala
