# Zignal's pinned copy of librustzcash

This branch is not an official Zcash release, and no support is offered for it.
It exists so that the Zignal app (https://github.com/Zkignal/zignal) builds
against one fixed, public commit. For anything else, use the releases of
https://github.com/zcash/librustzcash.

## What it is

Commit `9a3ffd33a8cd05be03d3fddceeeb571cb3208b61` of zcash/librustzcash (the
`zcash_client_backend` 0.25.0 release plus the update to arti 0.44), with three
changes backported from upstream `main` so that a wallet built on it follows the
NU8 network upgrade:

1. `bf512ee5b884a4852c71585d4ddced8c409b291a`: the NU8 network upgrade and its
   consensus branch ID, 0x42E13092.
2. `ec819291632edf632b1f785484295f95edc245c6`: the Testnet activation height,
   4,726,000.
3. `e9a721412369caeb806f36e3b77aa5a44be0a117`: the Mainnet activation height,
   3,685,000.

Each commit message says what was taken and what was left out.

## What it does not have

- Version 7 transactions. This revision builds version 6 and reads versions 5
  and 6, which stay valid after NU8 (ZIP 280).
- The NU8 rule that refuses new Sapling deposits (ZIP 219).
- Anything else added to upstream `main` after the 0.25.0 release.

## License

The same as upstream: MIT or Apache-2.0, at your option. See `LICENSE-MIT` and
`LICENSE-APACHE`.
