# clone-lin-lfj-safecast

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `SafeCast`
(uint64-scale leftover of `safeN(uint256 x)` as a checked downcast
`x in [0, 2^n-1]` for `n in {8,16,24,32,40,48,56}`, leftover of
`if ((y = uintN(x)) != x) revert SafeCast__ExceedsNBits()`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_safecast/`, `make lfj-safecast-proof`).

## What this is

Original LIN (`src/lin_lfj_safecast.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Operands are function arguments.

## What this is not

- Not mainnet uint256 / uint248 / uint64 / uint128 / host uintN assignment-in-condition parity
- Host `(y = uintN(x)) != x` truncation is **not executed**
- LiquidityMath.addDelta leftover, PackedUint128Math leftover, Encoded leftover, LiquidityConfigurations leftover and PositionInfo leftover are cloned separately
- n>56 (including 64/128/160/248/256), WAD-scale operands and negatives fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `safe8(255)=255`; `safe8(256)` fail-closes
- `safe16(10000)=10000` (bps leftover); `safe16(65536)` fail-closes
- `safe24(16777215)=16777215` (bin-id leftover); `safe24(16777216)` fail-closes
- `safe40(1000000000000)=1000000000000` (timestamp leftover)
- `safe56(72057594037927935)=72057594037927935`; `+1` fail-closes
- reconstruction identities hold on specified in-range vectors
- WAD / n=64 / n=248 / n=256 / negatives fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/SafeCast.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `aac542c5a6d40355bebb607e9bcdec8e32d088c0` SHA-256 `e117c36aced3fa0fb2c71b67e452a963835e3b763bbe414ac9468182a2fc86b9`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
