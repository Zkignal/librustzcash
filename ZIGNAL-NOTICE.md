# Zignal's pinned copy of librustzcash

This branch is not an official Zcash release, and no support is offered for it.
It exists so that the Zignal app (https://github.com/Zkignal/zignal) builds
against one fixed, public commit. For anything else, use the releases of
https://github.com/zcash/librustzcash.

## What it is

Commit `799b3a02eff51936c81f1f67a1c9ac5934b609c0` of zcash/librustzcash (the
`zcash_client_sqlite` 0.24.0 release, made right after `zcash_client_backend`
0.26.0), with three changes that upstream merged into `main` on December 24,
2026 and had not released by then:

1. `e7bcc6e255299cf25e5aec8ba6f8e4ea49f811ed`: Rust 1.92 is the oldest version
   supported.
2. `f659ba50d1575941045649fd7cc1efe0bc4eac6d`: the Tor client moves from arti
   0.44 to 0.49, which has several security fixes.
3. `5a244cc48fde34c40245451406d4cb503b2141b7`: the wallet database moves to
   rusqlite 0.42, whose SQLite has the fix for RUSTSEC-2026-0459.

Each commit message says what was taken and what was left out. The `Cargo.lock`
here is the one from before these changes; the app has its own.

## Branches

- `zignal/arti-049-on-zcb-0.26.0`: this branch.
- `zignal/nu8-on-zcb-0.25.0` and `zignal/fee-on-zcb-0.25.0`: older ones, on the
  0.25.0 release.

Zignal goes back to the released crates when a release has these changes.

## License

The same as upstream: MIT or Apache-2.0, at your option. See `LICENSE-MIT` and
`LICENSE-APACHE`.
