# NOTICE

`bytesize` (`Blood-Libs/bytesize`) is an independent, clean-room pure Blood
implementation of semantic byte count representations, exact integer decimal
parsing, and IEEE-754 human-readable SI/IEC byte and bit formatting.

## Upstream Reference Studied

- **Project:** `hyunsik/bytesize` / `bytesize-rs/bytesize` (crate `bytesize` `2.9.0`, 137.1M+ downloads on crates.io)
  - **Repository:** <https://github.com/bytesize-rs/bytesize> (also <https://github.com/hyunsik/bytesize>)
  - **Crates.io `bytesize 2.9.0` VCS SHA (`.cargo_vcs_info.json`):** `c904bae4bb7c12fc28e69f956bad8ec307f20fa3`
  - **Upstream Git `HEAD` inspected:** `c904bae4bb7c12fc28e69f956bad8ec307f20fa3`
  - **Original Authors / Copyright:** Hyunsik Choi (`<hyunsik.choi@gmail.com>`), MrCroxx (`<mrcroxx@outlook.com>`), Rob Ede (`<robjtede@icloud.com>`), and `bytesize` contributors
  - **Original License:** Apache License, Version 2.0 (`Apache-2.0`)

## Semantics Implemented

- **SI (decimal) & IEC (binary) byte constants:** `B`, `KB`..`EB` (`10^3`..`10^18`),
  `KIB`..`EIB` (`2^10`..`2^60`), `Unit` metadata (`bytes()`, canonical `symbol()`),
  and top-level/constructor helpers.
- **Exact decimal-fraction parser (`parse.blood`):** right-to-left `u64` integer
  carry scaling (`scaled_bytes`), strict `' '`/`'\t'` whitespace boundaries,
  case-insensitive SI/IEC unit suffixes (`B`, `K`/`KB`, `M`/`MB`, `G`/`GB`, `T`/`TB`,
  `P`/`PB`, `E`/`EB`, `Ki`/`KiB`, `Mi`/`MiB`, `Gi`/`GiB`, `Ti`/`TiB`, `Pi`/`PiB`,
  `Ei`/`EiB`), `bytesize 2.9.0`-parity saturating `parse`/`parse_bytes` plus strict
  overflow-checking `parse_checked`/`parse_bytes_checked`.
- **IEEE-754 bit-exact human-readable formatting (`display.blood`):** all six
  `bytesize 2.9.0` display modes (`iec`, `iec_short`, `si`, `si_short`, `iec_bits`,
  `si_bits`), `rounds_up_to_unit` carry promotion into the next unit, exact
  round-half-to-even formatting for default `.1` and arbitrary precision via exact
  `f64` mantissa extraction (`to_bits()`), and zero-allocation `format_into`.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
