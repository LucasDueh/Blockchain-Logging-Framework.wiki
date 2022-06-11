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

### Determining a Suitable Block Range
In order to extract meaningful data, it is necessary to find out a block range that holds lots of transactions related to the DApp under scrutiny. A suitable time frame can be inferred by visiting the DApp-related etherscan page and then navigating to the time series graph under `Analytics > Transactions`. To get the block by date, a suitable npm package is [ethereum-block-by-date](https://www.npmjs.com/package/ethereum-block-by-date).

## DApps

### SportCrypt
* Contract(s): [SportCrypt (0x37304b0AB297f13F5520c523102797121182fb5B)](https://etherscan.io/address/0x37304b0ab297f13f5520c523102797121182fb5b#code)
* Path: ```src/main/resources/thesis/alchemix/sportcrypt.bcql```
* GitHub: [https://github.com/sportcrypt/sportcrypt-contract](https://github.com/sportcrypt/sportcrypt-contract)

### Alchemix
* Contract(s): [Alchemist (0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd)](https://etherscan.io/address/0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd)
* Path: ```src/main/resources/thesis/alchemix/alchemix.bcql```
* Documentation: [https://alchemix-finance.gitbook.io/user-docs/](https://alchemix-finance.gitbook.io/user-docs/)

### Uniswap V2
* Contract(s):
  * [UniswapV2Factory (0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)](https://etherscan.io/address/0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f)
  * [Router02 (0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)](https://etherscan.io/address/0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)
* Path: ```src/main/resources/thesis/alchemix/uniswap_TOKEN.bcql```
* Documentation: [https://docs.uniswap.org/protocol/V2/introduction](https://docs.uniswap.org/protocol/V2/introduction)

### Axie Infinity
* Path: ```src/main/resources/thesis/alchemix/axie_infinity.bcql```
* Whitepaper: [https://whitepaper.axieinfinity.com](https://whitepaper.axieinfinity.com)

### Crypto Kitties
* Path: ```src/main/resources/thesis/alchemix/crypto_kitties.bcql```
* Whitepaper: [https://drive.google.com/file/d/1soo-eAaJHzhw_XhFGMJp3VNcQoM43byS/view](https://drive.google.com/file/d/1soo-eAaJHzhw_XhFGMJp3VNcQoM43byS/view)