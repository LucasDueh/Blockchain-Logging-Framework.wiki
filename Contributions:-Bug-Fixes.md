The following functionalities work as intended now.

### Allowing Empty Sender and Recipient Address Lists

```
BLOCKS (0) (100000) {
    TRANSACTIONS () () {
        // empty list implies 'ANY'
    }

    TRANSACTIONS () (0x1eD3d2c916cab00631cce4b08a7F880d4Badae94) {
        ...
    }

    TRANSACTIONS (0x1eD3d2c916cab00631cce4b08a7F880d4Badae94) () {
        ...
    }
}
```

### Binary Conditional Expressions in Generic Filter

```
bool boolA = true;
bool boolB = false;
IF (boolA || boolB) {
    // this will get executed
}

IF (boolA && boolB) {
    // this not
}
```