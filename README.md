# 🪙 Decentralized Stablecoin Engine (DSC Engine)

This project is a **Foundry-based DeFi system** that simulates a fully functional **collateral-backed stablecoin protocol** — similar in concept to MakerDAO’s DAI system.

You can mint a stablecoin (DSC), deposit collateral (WETH / WBTC), redeem collateral, and check balances — also within a local blockchain using **Anvil**.

---

## 🧠 Overview

The **DSC Engine** acts as the core smart contract that:
- Allows users to **deposit collateral** (ETH or BTC wrapped tokens)
- **Mints stablecoins** backed by that collateral
- Enables **redemption** and **withdrawal** when the system is healthy
- Tracks user balances and system health through oracles and liquidation ratios

---

## ⚙️ Tools Used

| Tool | Description |
|------|--------------|
| **Foundry** | Smart contract development toolkit for Solidity |
| **Anvil** | Local Ethereum blockchain for testing |
| **Forge** | Compiler, testing, and deployment tool |
| **Cast** | CLI for interacting with deployed contracts |

---

## 🧩 Setup

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/Chimajax/foundryDefiDSCEngine.git
cd foundry-defi-stablecoin-f23
forge build
```


## StableCoin Creation
Creating a Stable Coin - Decentralized Stable Coin (DSC)

## Properties
* Relative Stability = Pegged/Anchored to $1 USD
    * Chainlink Price Feed
    * Set a function to exchange ETH&BTC to USD

* Stability Mechanism = Algorithmic(Decentralized)
    * People can only mint stable coin with enough colletral(Coded)

* Collateral: Exogenous(Using Crypto)
    * wETH
    * wBTC

## Run Tests from -Test folder- or **Start a local Blockchain**

* Start a Local Blockchain

```bash 
    anvil
```

* In another terminal:

```bash
forge script script/DeployDSC.s.sol --rpc-url http://127.0.0.1:8545 --broadcast
```

## Example Interaction

* Get your WETH/WBTC Address
```bash
cast call <DSC_ENGINE_CA> \ "getCollateralTokens()(address[])" \ --rpc-url $rpc
```

* Different types of interactions

```bash
# Deposit and Mint DSC
cast send <DSC_ENGINE_CA> "depositCollateralAndMint(address,uint256,uint256)" <WETH> 100e18 50e18 --rpc-url $RPC --private-key $PK

# Redeem 50 WETH
cast send <DSC_ENGINE_CA> "redeemCollateral(address,uint256)" <WETH> 50e18 --rpc-url $RPC --private-key $PK

# Withdraw ETH
cast send <WETH_CA> "withdraw(uint256)" 50e18 --rpc-url $RPC --private-key $PK

# Check Balance
cast balance $USER

```

* Contracts
    * DecentralizedStableCoin.sol — ERC20 stablecoin logic

    * DSCEngine.sol — Handles deposits, minting, redemptions, and system health

    * OracleLib.sol — Fetches and normalizes price data from Chainlink

    * HelperConfig.sol — Manages deployment configuration per chain

* Note
- This project was deployed and tested locally using Anvil.

- You can successfully:

    - Mint any or 100 DSC backed by 100 WETH

    - Redeem 50 WETH

    - Verify updated WETH balance after Depositing

* Gas estimation reverts indicate withdrawal guardrails (e.g., insufficient allowance, system health ratio).

**Feel free to try it out**