# Warm Fuzzies (ﷺ) Token — Source Reconstruction

Token contract at [`0x9535932d6d5262e5beff6a75b19f092be3b5fba8`](https://etherscan.io/address/0x9535932d6d5262e5beff6a75b19f092be3b5fba8).

- **Deployed**: 2016-06-02 (block 1,628,149)
- **Deployer**: `0x5640a367178bce2e41b999b35c1aea21faadd798`
- **Compiler**: soljson v0.3.1+commit.c492d9be (optimizer enabled)
- **Runtime size**: 3,125 bytes
- **Verification**: Source reconstructed from on-chain bytecode

## Summary

Warm Fuzzies is a 2016 ERC-20-like token built on the ConsenSys MyAdvancedToken template, simplified to include only a buy-side market (no sellPrice, no sell() function). Adds owner-callable `withdraw(uint256)`, `destroy()` (selfdestruct), and the unusual buy() pattern with msg.value-modulo refund-on-overpayment.

## Storage layout

| Slot | Type | Name |
|---|---|---|
| 0 | address | owner |
| 1 | string | standard ("Token 0.1") |
| 2 | string | name |
| 3 | string | symbol |
| 4 | uint8 | decimals |
| 5 | uint256 | totalSupply |
| 6 | uint256 | buyPrice |
| 7 | mapping | balanceOf |
| 8 | mapping | frozenAccount |
| 9 | mapping | allowance |

## Function selectors (20)

| Selector | Function |
|---|---|
| `06fdde03` | name() |
| `18160ddd` | totalSupply() |
| `23b872dd` | transferFrom(address,address,uint256) |
| `2e1a7d4d` | withdraw(uint256) |
| `313ce567` | decimals() |
| `5a3b7e42` | standard() |
| `70a08231` | balanceOf(address) |
| `79c65068` | mintToken(address,uint256) |
| `83197ef0` | destroy() |
| `8620410b` | buyPrice() |
| `8da5cb5b` | owner() |
| `91b7f5ed` | setPrice(uint256) |
| `95d89b41` | symbol() |
| `a6f2ae3a` | buy() |
| `a9059cbb` | transfer(address,uint256) |
| `b414d4b6` | frozenAccount(address) |
| `cae9ca51` | approveAndCall(address,uint256,bytes) |
| `dd62ed3e` | allowance(address,address) |
| `e724529c` | freezeAccount(address,bool) |
| `f2fde38b` | transferOwnership(address) |

## Verification status

This is a **source reconstruction**: all 20 selectors match on-chain, all function bodies semantically match the on-chain bytecode and the EthereumHistory decompilation. The reconstructed source compiles to 3,076 bytes (49 bytes shorter than the 3,125-byte on-chain runtime); the difference is in solc 0.3.1's helper-block placement, not in the function logic.

The compiler version is pinned by:
- Optimized dispatcher signature (`60e060020a 600035 04 63XXXXXXXX`)
- Gas stipend `PUSH2 0x61da` (25050) for `.call.value()` in approveAndCall
- Era (Homestead, 2016-06)

Compile with:
```
solc --bin-runtime --optimize WarmFuzzies.sol
```
