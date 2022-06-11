## General

### Connecting to an Ethereum Node
A connection to an Ethereum node is required. This can be done by setting up an own node or by making use of cloud-based services.
The following endpoints have been instantiated by the cloud-based services [Alchemy](https://www.alchemy.com) and [Infura](https://infura.io):
* ```wss://eth-mainnet.alchemyapi.io/v2/43UD7sDV0NX1hgJIZZms5btltccfFqqN```
* ```wss://mainnet.infura.io/ws/v3/ecc103e7c4f4426ab15fb39e38176d67```

### Manifest Standard Settings
```
SET BLOCKCHAIN "Ethereum";
SET OUTPUT FOLDER "./output";
SET ABORT ON EXCEPTION false;
SET EMISSION MODE "default batching";
SET CONNECTION "wss://eth-mainnet.alchemyapi.io/v2/43UD7sDV0NX1hgJIZZms5btltccfFqqN";
```

### Contract ABI
The ABI of a contract can be copied from the respective Etherscan page by navigating to `Contract > Contract ABI > Copy ABI to Clipboard`.

### Determining a Suitable Block Range
In order to extract meaningful data, it is necessary to find out a block range that holds lots of transactions related to the DApp under scrutiny. A suitable time frame can be inferred by visiting the DApp-related Etherscan page and then navigating to the time series graph under `Analytics > Transactions`. To get the block by date, a suitable npm package is [ethereum-block-by-date](https://www.npmjs.com/package/ethereum-block-by-date).

Example Script (written in JavaScript):

```
const EthDater = require('ethereum-block-by-date');
const provider = new ethers.providers.CloudflareProvider();

const dater = new EthDater(
  provider // Ethers provider, required.
);

const getBlockNumbers = async () => {
  let startBlock = await dater.getDate(
    '2019-03-14T00:00:00Z', // Date, required. Any valid moment.js value: string, milliseconds, Date() object, moment() object.
    true, // Block after, optional. Search for the nearest block before or after the given date. By default true.
    false // Refresh boundaries, optional. Recheck the latest block before request. By default false.
  );

  let endBlock = await dater.getDate(
    '2019-03-17T00:00:00Z',
    true,
    false
  );

  console.log(startBlock);
  console.log(endBlock);
};
```

## DApps
For each examined DApp, the contract names and addresses, the links to related Etherscan pages, the path to the manifest document and a link to the documentation/whitepaper/Github are supplied.

### SportCrypt
* Solidity Events
* Contract(s): [SportCrypt (0x37304b0AB297f13F5520c523102797121182fb5B)](https://etherscan.io/address/0x37304b0ab297f13f5520c523102797121182fb5b#code)
* Process Activities (solely based on Solidity events):
  * _Match Created_
  * _Positions Set_ 
    * Solidity Event: `LogTrade(address indexed takerAccount,address indexed makerAccount,uint256 indexed matchId,uint256 orderHash,uint8 orderDirection,uint8 price,uint256 longAmount,int256 newLongPosition,uint256 shortAmount,int256 newShortPosition)`
  * _Positions Set Error_
    * Solidity Event: `LogTradeError(address indexed takerAccount,address indexed makerAccount,uint256 indexed matchId,uint256 orderHash,uint16 status)`
  * _Position Cancelled_
    * Solidity Event: `LogOrderCancel(address indexed account,uint256 indexed matchId,uint256 orderHash)`
  * _Reward Claimed_
    * Solidity Event: `LogClaim(address indexed account,uint256 indexed matchId,uint256 amount)`
  * _Match Finalized_
    * Solidity Event: `LogFinalizeMatch(uint256 indexed matchId,uint8 finalPrice)`
* Path to Manifest: ```src/main/resources/thesis/alchemix/sportcrypt.bcql```
* GitHub: [https://github.com/sportcrypt/sportcrypt-contract](https://github.com/sportcrypt/sportcrypt-contract)

### Alchemix
* Contract(s): [Alchemist (0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd)](https://etherscan.io/address/0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd)
* Process Activities:
  * Correspond to public/external functions
* Path to Manifest: ```src/main/resources/thesis/alchemix/alchemix.bcql```
* Documentation: [https://alchemix-finance.gitbook.io/user-docs/](https://alchemix-finance.gitbook.io/user-docs/)

### Uniswap V2
* Contract(s):
  * [UniswapV2Factory (0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)](https://etherscan.io/address/0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)
  * [Router02 (0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)](https://etherscan.io/address/0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)
  * Instances of UniswapV2Pair:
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
* Process Activities (based on Solidity events and functions):
  * _Pair Created_
    * Solidity Event: `PairCreated(address indexed token0,address indexed token1,address pair, uint256 noname)` of contract [UniswapV2Factory](https://etherscan.io/address/0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)
  * _Tokens Burned_
    * Solidity Event: `Burn(address indexed sender,uint256 amount0,uint256 amount1,address indexed to)` of respective Pair contract
  * _Tokens Minted_
    * Solidity Event: `Mint(address indexed sender,uint256 amount0,uint256 amount1)` of respective Pair contract
  * _Tokens Swapped_
    * Solidity Event: `Swap(address indexed sender,uint256 amount0In,uint256 amount1In,uint256 amount0Out,uint256 amount1Out,address indexed to)` of respective Pair contract
  * _Tokens Synced_
    * Solidity Event: `Sync(uint112 reserve0,uint112 reserve1)` of respective Pair contract
  * _Tokens Skimmed_
    * Solidity Function: `skim(address to)` of respective Pair contract
  * Furthermore: Activities corresponding to public/external functions of [UniswapV2Router](https://etherscan.io/address/0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)
* Path to manifests (there is one manifest per Pair contract):
  * ```src/main/resources/thesis/alchemix/uniswap_XYZ.bcql```
* Documentation: [https://docs.uniswap.org/protocol/V2/introduction](https://docs.uniswap.org/protocol/V2/introduction)

### Axie Infinity
* Contract(s): [Axie Infinity: AXIE Token (0xF5b0A3eFB8e8E4c201e2A935F110eAaF3FFEcb8d)](https://etherscan.io/address/0xF5b0A3eFB8e8E4c201e2A935F110eAaF3FFEcb8d)
* Process Activities (based on Solidity events):
  * _Axie Spawned_
    * Solidity Event: `AxieSpawned(uint256 indexed _axieId,address indexed _owner,uint256 _genes)`
  * _Axie Retired_
    * Solidity Event: `AxieRetired(uint256 indexed _axieId)`
  * _Axie Evolved_
    * Solidity Event: `AxieEvolved(uint256 indexed _axieId,uint256 _oldGenes,uint256 _newGenes)`
  * _Axie Rebirthed_
    * Solidity Event: `AxieRebirthed(uint256 indexed _axieId,uint256 _genes)`
* Path to manifest: ```src/main/resources/thesis/alchemix/axie_infinity.bcql```
* Whitepaper: [https://whitepaper.axieinfinity.com](https://whitepaper.axieinfinity.com)

### Crypto Kitties
* Contract(s):
  * [CryptoKitties: Core (0x06012c8cf97BEaD5deAe237070F9587f8E7A266d)](https://etherscan.io/address/0x06012c8cf97bead5deae237070f9587f8e7a266d)
  * [CryptoKitties: Sales Auction (0xb1690C08E213a35Ed9bAb7B318DE14420FB57d8C)](https://etherscan.io/address/0xb1690C08E213a35Ed9bAb7B318DE14420FB57d8C#code)
  * [CryptoKitties: Siring Auction (0xC7af99Fe5513eB6710e6D5f44F9989dA40F27F26)](https://etherscan.io/address/0xc7af99fe5513eb6710e6d5f44f9989da40f27f26)
* Process Activities based on Solidity events and functions. In the thesis, only the functions and events related to the `Transfer` event were highlighted:
  * `transfer(address _to,uint256 _tokenId)`
  * `transferFrom(address _from,address _to,uint256 _tokenId)`
  * `Transfer(address from, address to, uint256 tokenId)`
  * `bid(uint256 _tokenId)`
* Path to manifest: ```src/main/resources/thesis/alchemix/crypto_kitties.bcql```
* Whitepaper: [https://drive.google.com/file/d/1soo-eAaJHzhw_XhFGMJp3VNcQoM43byS/view](https://drive.google.com/file/d/1soo-eAaJHzhw_XhFGMJp3VNcQoM43byS/view)