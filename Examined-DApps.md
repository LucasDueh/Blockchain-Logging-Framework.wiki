## Process Mining on Ethereum DApps
For each examined DApp, the contract names and addresses, the links to related Etherscan pages, the path to the manifest document and a link to the documentation/whitepaper/Github are supplied.

### Manifest Standard Settings
```
SET BLOCKCHAIN "Ethereum";
SET OUTPUT FOLDER "./output";
SET ABORT ON EXCEPTION false;
SET EMISSION MODE "default batching";
SET CONNECTION "wss://eth-mainnet.alchemyapi.io/v2/43UD7sDV0NX1hgJIZZms5btltccfFqqN";
```

### SportCrypt
SportCrypt is a betting platform that allows users to bet on sports events.
It was the first Ethereum-based sportsbetting exchange launched in 2017.
The next iteration of SportCrypt by the same developers is called [Degens](https://degens.com).
Each process instance corresponds to a sport match that users place their biddings on and is identified by its generated match id.

* Contract(s): [SportCrypt (0x37304b0AB297f13F5520c523102797121182fb5B)](https://etherscan.io/address/0x37304b0ab297f13f5520c523102797121182fb5b#code)
* Process Instance: Each process instance corresponds to a sports match users can bet on and is identified by its match id.
* Process Activities (solely based on Solidity events):
  * _Match Created_: The betting market for the match has opened
    * The contract does not have an explicit log entry that signals the creation of a match. This event is written to the log whenever one of the other log entries is read and the value of `matchId` was read the first time, thus, identifying a new process instance.
  * _Positions Set_: A user sets his positions on the match
    * Solidity Event: `LogTrade(address indexed takerAccount,address indexed makerAccount,uint256 indexed matchId,uint256 orderHash,uint8 orderDirection,uint8 price,uint256 longAmount,int256 newLongPosition,uint256 shortAmount,int256 newShortPosition)`
  * _Positions Set Error_: An error occurred after a user attempted to set his position
    * Solidity Event: `LogTradeError(address indexed takerAccount,address indexed makerAccount,uint256 indexed matchId,uint256 orderHash,uint16 status)`
  * _Position Cancelled_: A user cancels his position
    * Solidity Event: `LogOrderCancel(address indexed account,uint256 indexed matchId,uint256 orderHash)`
  * _Reward Claimed_: A user claims his reward
    * Solidity Event: `LogClaim(address indexed account,uint256 indexed matchId,uint256 amount)`
  * _Match Finalized_: The betting market for the match has closed
    * Solidity Event: `LogFinalizeMatch(uint256 indexed matchId,uint8 finalPrice)`
* Path to Manifest: ```src/main/resources/thesis/alchemix/sportcrypt.bcql```
* [GitHub](https://github.com/sportcrypt/sportcrypt-contract)
* [Whitepaper](https://sportcrypt.com/whitepaper.pdf) (unfortunately, it seems to be offline)

### Alchemix
Alchemix is a DeFi platform that allows registered users take out loans, in the form of fungible tokens, that repay themselves over time.
First, the user has to deposit a collateral into a vault.
Then, the user selects the type of token for the loan and is able to borrow tokens equivalent to 50% of the value deposited, or less.
The application puts the collaterals of all users into liquidity pools and uses the interest of the deposited collaterals to repay the borrowed loan.
The generated value is referred to as the _yield_ and is specified on a yearly basis.
Harvested yield is aggregated and pays off the global debt of the system, reducing the debt of all depositors.
Whenever the debt is decreased, the user is able to _withdraw_ additional tokens until the 50% mark is reached again.
Once the yield has fully repaid the loan, or, alternatively, the user has paid back the borrowed loan, the user is able to get back his collateral.

Here, in order to generate a process model, we focus on exploiting external/public functions the user is able to call via transactions.
As a result, the process provides insight on how the average user interacts with the smart contract and what external functions are called most often.
Each process instance corresponds to a transaction initiator and is identified by the sender address.

* Contract(s): [Alchemist (0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd)](https://etherscan.io/address/0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd)
* Process Instance: Identified by sender address (`tx.from`)
* Process Activities (equal to the function names of the ABI entries):
  * _depositUnderlying_: Deposit tokens into the specified vault
  * _withdrawUnderlying_: Withdraw tokens from the specified vault
  * _repay_: Use external funds to pay off part of the loan
  * _liquidate_: Liquidate part of the deposited collateral to pay off part of the loan
  * _setUnderlyingTokenEnabled_: Sets an underlying token as either enabled or disabled (Can only be called by an admin)
* Path to Manifest: ```src/main/resources/thesis/alchemix/alchemix.bcql```
* [Documentation](https://alchemix-finance.gitbook.io/user-docs/)

### Uniswap V2
Uniswap V2 is a decentralized exchange (DEX), that allows swapping two ERC-20 tokens. The contract UniswapV2Pair is deployed for each registered pair of ERC-20 tokens. Each pair manages a liquidity pool that contains the reserves of the two respective tokens. Accounts that provide liquidity to the pools are called liquidity providers. Every time they provide liquidity (i.e., they create new tokens of the specified pair via a _mint_ function), they receive a fixed amount of liquidity tokens, relative to the amount provided. Each time a trader interacts with the contract to _swap_ his tokens, Uniswap applies a 0.30% fee to the trades. The fees are added to a pair-specific reserve that is later distributed to all liquidity providers. In order to get their deposits back and access the fees accrued, liquidity providers have to _burn_ a portion of their liquidity tokens, i.e., pay a fixed amount that is relative to the reclaimed liquidity. The contract UniswapV2Factory is a singleton factory contract that is responsible for the creation of pairs. Each time the reserves of a pool are updated, the two tokens that form the pair are _synced_. The function _skim_ has to be called by liquidity providers to withdraw tokens, when the amount of deposited tokens gets too high and reaches a certain threshold.

Each process instance is identified by the address of the deployed Pair contract. The identified process activities are Pair Created, Liquidity Tokens Burned, Liquidity Tokens Minted, Tokens Swapped, Tokens Synced and Tokens Skimmed. For this DApp, there is one manifest per smart contract. The reason for this is that, for each examined Pair contract, the block range takes different values. Thus, the resulting event log was manually put together by merging the individual event logs associated with the examined Pair contracts.

* Contract(s):
  * [UniswapV2Factory (0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)](https://etherscan.io/address/0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)
  * [Router02 (0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)](https://etherscan.io/address/0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)
  * Instances of UniswapV2Pair (a sample of 12 deployed Pair contracts that are most interacted with by users):
    * [UniswapV2Pair: AMPL (0xc5be99A02C6857f9Eac67BbCE58DF5572498F40c)](https://etherscan.io/address/0xc5be99a02c6857f9eac67bbce58df5572498f40c#code)
    * [UniswapV2Pair: CORE (0x32ce7e48debdccbfe0cd037cc89526e4382cb81b)](https://etherscan.io/address/0x32ce7e48debdccbfe0cd037cc89526e4382cb81b)
    * [UniswapV2Pair: DAI (0xa478c2975ab1ea89e8196811f51a7b7ade33eb11)](https://etherscan.io/address/0xa478c2975ab1ea89e8196811f51a7b7ade33eb11)
    * [UniswapV2Pair: FEI-TRIBE (0x9928e4046d7c6513326cCeA028cD3e7a91c7590A)](https://etherscan.io/address/0x9928e4046d7c6513326cCeA028cD3e7a91c7590A)
    * [UniswapV2Pair: FOX (0x470e8de2eBaef52014A47Cb5E6aF86884947F08c)](https://etherscan.io/address/0x470e8de2eBaef52014A47Cb5E6aF86884947F08c)
    * [UniswapV2Pair: Pickle (0xdc98556Ce24f007A5eF6dC1CE96322d65832A819)](https://etherscan.io/address/0xdc98556Ce24f007A5eF6dC1CE96322d65832A819)
    * [UniswapV2Pair: SAND 21 (0x3dd49f67E9d5Bc4C5E6634b3F70BfD9dc1b6BD74)](https://etherscan.io/address/0x3dd49f67E9d5Bc4C5E6634b3F70BfD9dc1b6BD74#code)
    * [UniswapV2Pair: SUSHI (0xCE84867c3c02B05dc570d0135103d3fB9CC19433)](https://etherscan.io/address/0xCE84867c3c02B05dc570d0135103d3fB9CC19433#code)
    * [UniswapV2Pair: UNI 6 (0xd3d2E2692501A5c9Ca623199D38826e513033a17)](https://etherscan.io/address/0xd3d2E2692501A5c9Ca623199D38826e513033a17)
    * [UniswapV2Pair: USDC (0xB4e16d0168e52d35CaCD2c6185b44281Ec28C9Dc)](https://etherscan.io/address/0xB4e16d0168e52d35CaCD2c6185b44281Ec28C9Dc)
    * [UniswapV2Pair: USDT (0x0d4a11d5EEaaC28EC3F61d100daF4d40471f1852)](https://etherscan.io/address/0x0d4a11d5EEaaC28EC3F61d100daF4d40471f1852#code)
    * [UniswapV2Pair: WBTC (0xBb2b8038a1640196FbE3e38816F3e67Cba72D940)](https://etherscan.io/address/0xBb2b8038a1640196FbE3e38816F3e67Cba72D940)
* Process Instance: Identified by the address of the deployed Pair contract
* Process Activities (based on Solidity events and functions):
  * _Pair Created_: The Pair contract was deployed on Ethereum
    * Solidity Event: `PairCreated(address indexed token0,address indexed token1,address pair, uint256 noname)` of contract [UniswapV2Factory](https://etherscan.io/address/0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)
  * _Tokens Burned_: Liquidity tokens are burned
    * Solidity Event: `Burn(address indexed sender,uint256 amount0,uint256 amount1,address indexed to)` of respective Pair contract
  * _Tokens Minted_: New tokens of the specified pair minted
    * Solidity Event: `Mint(address indexed sender,uint256 amount0,uint256 amount1)` of respective Pair contract
  * _Tokens Swapped_: A user swapped tokens
    * Solidity Event: `Swap(address indexed sender,uint256 amount0In,uint256 amount1In,uint256 amount0Out,uint256 amount1Out,address indexed to)` of respective Pair contract
  * _Tokens Synced_: The specified pair of tokens are synced
    * Solidity Event: `Sync(uint112 reserve0,uint112 reserve1)` of respective Pair contract
  * _Tokens Skimmed_: A liquidity provider called the function `skim` to withdraw tokens that reached over threshold
    * Solidity Function: `skim(address to)` of respective Pair contract
  * Furthermore: Activities corresponding to public/external functions of [UniswapV2Router](https://etherscan.io/address/0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)
* Path to manifests (there is one manifest per Pair contract):
  * ```src/main/resources/thesis/alchemix/uniswap_XYZ.bcql```
* [Documentation](https://docs.uniswap.org/protocol/V2/introduction)
* Note: Looking at the source code provides the valuable insight that `skim` is a low-level function that is called only from contracts which perform important safety checks. Thus, each execution of this function is triggered by an internal transaction. As of now, the BLF is not able to capture internal transactions, and, consequently, the event `Tokens Skimmed` cannot be detected.

### Axie Infinity
AxieInfinity is a NFT-based online video game in which users can collect digital assets called _axies_ that can be collected, battled and traded.
Each process instance corresponds to the lifecycle of an axie and is uniquely identified by the id of the axie.

* Contract(s): [Axie Infinity: AXIE Token (0xF5b0A3eFB8e8E4c201e2A935F110eAaF3FFEcb8d)](https://etherscan.io/address/0xF5b0A3eFB8e8E4c201e2A935F110eAaF3FFEcb8d)
* Process Instance: Identified by the id of the axie
* Process Activities (based on Solidity events):
  * _Axie Spawned_: A new axie was created
    * Solidity Event: `AxieSpawned(uint256 indexed _axieId,address indexed _owner,uint256 _genes)`
  * _Axie Retired_: An axie was retired
    * Solidity Event: `AxieRetired(uint256 indexed _axieId)`
  * _Axie Evolved_: An axie was evolved
    * Solidity Event: `AxieEvolved(uint256 indexed _axieId,uint256 _oldGenes,uint256 _newGenes)`
  * _Axie Rebirthed_: An axie was rebirthed
    * Solidity Event: `AxieRebirthed(uint256 indexed _axieId,uint256 _genes)`
* Path to manifest: ```src/main/resources/thesis/alchemix/axie_infinity.bcql```
* [Whitepaper](https://whitepaper.axieinfinity.com)

### Crypto Kitties
CryptoKitties is an application for collecting and trading NFTs called _kitties_.
A kitty is a digital asset owned by an Ethereum account that can be traded with other users.
Additionally, a kitty can be paired with other cats to breed new kitty.
Kitties can be auctioned.
Then, other users can place a bid in these auctions to become the new owner of the kitty.
Each process instance corresponds to the lifecycle of a kitty and is uniquely identified by the id of the kitty.

A more in-depth case study on CryptoKitties conducted by Klinkmüller et al. can be found [here](https://ingo-weber.github.io/dapp-data/cryptokitties.html).

* Contract(s):
  * [CryptoKitties: Core (0x06012c8cf97BEaD5deAe237070F9587f8E7A266d)](https://etherscan.io/address/0x06012c8cf97bead5deae237070f9587f8e7a266d)
  * [CryptoKitties: Sales Auction (0xb1690C08E213a35Ed9bAb7B318DE14420FB57d8C)](https://etherscan.io/address/0xb1690C08E213a35Ed9bAb7B318DE14420FB57d8C#code)
  * [CryptoKitties: Siring Auction (0xC7af99Fe5513eB6710e6D5f44F9989dA40F27F26)](https://etherscan.io/address/0xc7af99fe5513eb6710e6d5f44f9989da40f27f26)
* Process Instance: Identified by the id of the kitty
* Process Activities based on Solidity events and functions. In the thesis, only the functions and events related to the `Transfer` event were highlighted:
  * `transfer(address _to,uint256 _tokenId)`: Transfer the token to another user
  * `transferFrom(address _from,address _to,uint256 _tokenId)`: Transfer the token to another user. Requires approval
  * `Transfer(address from, address to, uint256 tokenId)`: The ownership of a kitty changed
  * `bid(uint256 _tokenId)`: Make a bidding on an auction
* Path to manifest: ```src/main/resources/thesis/alchemix/crypto_kitties.bcql```
* [Whitepaper](https://drive.google.com/file/d/1soo-eAaJHzhw_XhFGMJp3VNcQoM43byS/view)