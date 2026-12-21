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

And three more, so that it pays the standard fee in force since Mainnet block
3,590,000 (ZIP 2009: 1,000 zatoshis per logical action instead of 5,000):

4. `9435e48656381d2aef3cd2924741f77c4559639d`: the standard ZIP 317 fee rule
   follows the ZIP 2009 schedule.
5. `f2b0cb1c219b89aa8878e67a6ec2b7cd55530c35`: the wallet's change and dust
   handling follow that schedule.
6. `46de660d3f25f5c92fdbaaefb8385b7840831790`: the wallet database counts a note
   as too small to spend by the fee at the height it would be spent at.

Each commit message says what was taken and what was left out.

## Branches

- `zignal/nu8-on-zcb-0.25.0`: changes 1 to 3.
- `zignal/fee-on-zcb-0.25.0`: that branch plus changes 4 to 6.

## What it does not have

- Version 7 transactions. This revision builds version 6 and reads versions 5
  and 6, which stay valid after NU8 (ZIP 280).
- The NU8 rule that refuses new Sapling deposits (ZIP 219).
- The rest of upstream's fee change (pull request 3283): the pool-migration
  crate still prices its transactions at 5,000 zatoshis per action.
- Anything else added to upstream `main` after the 0.25.0 release.

## License

The same as upstream: MIT or Apache-2.0, at your option. See `LICENSE-MIT` and
`LICENSE-APACHE`.
