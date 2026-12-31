# Dependency audit: no_std and determinism

Checked with `cargo build -p tpt-text --no-default-features` for
`thumbv7em-none-eabihf` and `wasm32-unknown-unknown`, using rustc 1.97.0.

| Crate | Version | no_std + alloc build |
| --- | --- | --- |
| rustybuzz | 0.20.1 | Passes with `default-features = false` |
| ttf-parser (via rustybuzz) | re-exported | Passes |
| unicode-bidi | 0.3.18 | Passes |
| tpt-text-linebreak (in-tree) | 0.1.0 | Passes (built as part of `tpt-text` above) |
| unicode-script | 0.5.8 | Passes |
| spin | 0.12.3 | Passes (`rwlock` feature) |

Notes:

- The crate root uses `#![cfg_attr(not(feature = "std"), no_std)]`. No `std`
  imports exist in `src/` outside tests.
- The MSRV of 1.75 is verified locally with `cargo +1.75.0 build` and
  `cargo +1.75.0 test` for `tpt-text` and `tpt-text-linebreak`. The CI MSRV job
  has not run yet.
- The Unicode crates lag the 18.0.0 test data: `unicode-bidi` 0.3.18 embeds Unicode 16.0.0,
  `unicode-script` 0.5.8 embeds 17.0.0. The conformance tests pass with no known failures.
  See [unicode-data.md](unicode-data.md).
- Determinism is achieved by integer-only layout math (`Fx`). The only float
  use is `Fx::from_f32` and `Fx::to_f32` at API boundaries.
