# clone-lin-uniswap-v4-tickmath

Experimental LIN clone of Uniswap v4 `TickMath.maxUsableTick` /
`minUsableTick` plus specified Q16 leftover `getSqrtPriceAtTick` /
`getTickAtSqrtPrice` (`|tick|<=16`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_tickmath/`, `make uniswap-v4-tickmath-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_tickmath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Spacing and tick are function arguments.

## What this is not

- Not mainnet uint160 / uint256 / int24 / Q64.96 Uniswap v4 TickMath parity
- Yul assembly, signextend, sar, sgt and CustomRevert are **not executed**
- TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes, SwapMath and LiquidityMath are cloned separately
- spacing<=0, spacing>32767 and |tick|>887272 fail-close; leftover |tick|>16 fail-closes
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/TickMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `e5dc4adca2983dae7cd159dcd321477973656104` SHA-256 `272d4f6d3ff9ae33596ebcdb84a71a3c2d4542ae8fb5c88ddf1aca8043f5d06b`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
