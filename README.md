# fdd-chain

A distributed blockchain implementation with peer-to-peer networking capabilities. This project demonstrates core blockchain concepts including proof-of-work mining, chain validation, and network synchronization across multiple nodes.

## Overview

fdd-chain is a proof-of-work blockchain built with Node.js that includes:

- **Blockchain Core**: Genesis block generation, block mining with adjustable difficulty, and chain validation
- **HTTP API**: REST endpoints for querying blocks and mining new ones
- **P2P Network**: WebSocket-based peer-to-peer communication for network synchronization
- **Proof of Work**: SHA-256 hashing with dynamic difficulty adjustment

## Features

- ⛓️ **Block Mining**: Implements proof-of-work with configurable difficulty levels
- 🔗 **Chain Validation**: Validates block hashes and chain integrity
- 🌐 **Peer-to-Peer**: Automatic peer discovery and chain synchronization
- 📊 **REST API**: Simple HTTP interface for blockchain interaction
- 🧪 **Test Suite**: Comprehensive Jest tests for blockchain components
- ⚡ **Dynamic Difficulty**: Adjusts mining difficulty based on block timing

## Tech Stack

- **Runtime**: Node.js
- **Dependencies**: body-parser, crypto-js, express, ws
- **Dev Dependencies**: jest, nodemon

## Project Structure

```
fdd-chain/
├── app/
│   ├── index.js          # Express server and HTTP API
│   └── p2p-server.js     # WebSocket P2P networking layer
├── blockchain/
│   ├── block.js          # Block class with mining logic
│   ├── block.test.js     # Block unit tests
│   ├── index.js          # Blockchain class with validation
│   └── index.test.js     # Blockchain unit tests
├── config.js             # Configuration constants (difficulty, mine rate)
├── dev-test.js           # Development testing utilities
├── package.json          # Project dependencies
├── generate-readme.js    # README generator script
└── README.md             # This file
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/carlosgrprr/fdd-chain.git
   cd fdd-chain
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

### Available Scripts

  - `npm test`: jest --watchAll
  - `npm dev-test`: nodemon dev-test
  - `npm start`: node ./app
  - `npm dev`: nodemon ./app

### Start a Node

Run the blockchain node with the default configuration:

```bash
npm start
```

This starts:
- HTTP server on port `3001` (configurable via `HTTP_PORT` env variable)
- P2P server on port `5001` (configurable via `P2P_PORT` env variable)

### Development Mode

For development with auto-reload on file changes:

```bash
npm run dev
```

### Testing

Run the test suite:

```bash
npm test
```

Run development tests:

```bash
npm run dev-test
```

## API Endpoints

### Get All Blocks

```
GET /blocks
```

Returns the current blockchain as a JSON array.

**Example**:
```bash
curl http://localhost:3001/blocks
```

### Mine a New Block

```
POST /mine
```

Mine a new block with the provided data.

**Request Body**:
```json
{
  "data": "Your block data here"
}
```

**Example**:
```bash
curl -X POST http://localhost:3001/mine \
  -H "Content-Type: application/json" \
  -d '{"data":"Transaction data"}'
```

## Running Multiple Nodes

To run multiple nodes and synchronize their chains, use environment variables to specify peer addresses.

### Terminal 1: Start primary node
```bash
npm start
```

### Terminal 2: Start secondary node
```bash
HTTP_PORT=3002 P2P_PORT=5002 PEERS=ws://localhost:5001 npm start
```

### Terminal 3: Start tertiary node (optional)
```bash
HTTP_PORT=3003 P2P_PORT=5003 PEERS=ws://localhost:5001,ws://localhost:5002 npm start
```

When you mine blocks on any node, the P2P network automatically synchronizes the blockchain across all connected nodes.

## Configuration

Edit `config.js` to adjust blockchain parameters:

- `DIFFICULTY`: Number of leading zeros required in block hash (current: 4)
- `MINE_RATE`: Target time for mining one block in milliseconds (current: 3000ms)

## How It Works

### Block Structure

Each block contains:
- `timestamp`: Block creation time
- `lastHash`: Hash of the previous block
- `hash`: SHA-256 hash of current block
- `data`: Block payload/transactions
- `nonce`: Counter used in proof-of-work
- `difficulty`: Current mining difficulty level

### Mining Process

1. Increment nonce value
2. Hash block data with current nonce
3. Check if hash starts with required number of zeros (determined by difficulty)
4. Repeat until valid hash is found
5. Difficulty adjusts based on time since last block

### Chain Validation

The blockchain validates:
- Genesis block matches expected values
- Each block's `lastHash` points to previous block's hash
- Each block's hash is correctly calculated
- Longest valid chain wins (consensus mechanism)

## Development Notes

- The project uses CommonJS modules (`"type": "commonjs"` in package.json)
- All cryptographic operations use SHA-256 hashing
- P2P communication sends the full chain on each connection
- Chain replacement occurs automatically when a longer valid chain is received

## License

ISC
