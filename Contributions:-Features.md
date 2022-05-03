## Transaction Input Filter

Checks whether the transaction input field of a transaction (with specified recipient address) matches the specified function signature.
If so, the input arguments can be accessed in the following block scope.

### Syntax

```
BLOCKS (0) (100000) {
    TRANSACTIONS () () {
        TRANSACTION INPUT (0x06012c8cf97BEaD5deAe237070F9587f8E7A266d) (giveBirth(uint256 matronId)) {
            ...
        }
    }
}
```

## Transaction Replay

A transaction replay is nested inside a transaction input filter. It invokes the re-execution of the related transaction and allows to capture the output of the underlying function call. Let the examined transaction be ```n```. A transaction replay requires the re-execution of all transactions ```m <= n-1```. Thus, a transaction replay takes a relatively long time to process.

### Syntax
Let us look at an example. Here, we have an external function of a smart contract written in Solidity. The output of the function is a uint256.

```
function giveBirth(uint256 _matronId)
    external
    returns(uint256)
{ ... }
```

The following code block enables capturing the input as well as the output of the function. The output variable is accessible in the following block scope.

```
BLOCKS (0) (100000) {
    TRANSACTIONS () () {
        TRANSACTION INPUT (0x06012c8cf97BEaD5deAe237070F9587f8E7A266d) (giveBirth(uint256 matronId)) {
            TRANSACTION REPLAY (uint kittyId) {
                ...
            }
        }
    }
}
```