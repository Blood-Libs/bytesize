# `bytesize` — Pure Blood Zero-Alloc Byte Count Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/bytesize/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/bytesize/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/bytesize@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/bytesize/](https://blood-libs.github.io/bytesize/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.779 ms | 2.910 ms | **Blood 3.74× faster** |
| WASM32 `Oz` gz | 4.0 KiB | 24.7 KiB | -84% |
| Native ELF / RSS | 150.8 KiB / 1912 KiB | 331.5 KiB / 2120 KiB | -55% ELF |
| LLVM Tests | 55/55 passed (0.96s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **semantic byte size library** in pure **Blood `v0.0.26`**
with full semantic parity against [`bytesize-rs/bytesize`](https://github.com/bytesize-rs/bytesize)
([`hyunsik/bytesize`](https://github.com/hyunsik/bytesize), `2.9.0`, 137.1M+ downloads, `Apache-2.0`).

## Capabilities & Scope

- **Core Types & SI/IEC Constants (`types.blood`):**
  - Exact SI (`B`, `KB = 1_000` .. `EB = 10^18`) and IEC (`KIB = 1_024` .. `EIB = 2^60`)
    constants plus top-level scaling helpers (`kb`, `kib`, ..., `eb`, `eib`).
  - `Unit` (`@derive(Copy, Eq, Hash, Show)`) with `bytes()`, canonical `symbol()`
    (`"B"`, `"kB"`, `"KiB"`, ...), and ASCII case-insensitive `parse`/`parse_bytes`.
  - `ByteSize` (`@derive(Copy, Eq, Ord, Hash, Show)`) with constructors (`zero`, `max`,
    `default`, `b`, `kb`..`eb`, `kib`..`eib`, `from_unit_checked`), conversions
    (`as_u64`, `as_kb`..`as_eib`, `as_unit`), and arithmetic (`add`, `sub`, `mul`, `div`,
    `checked_add`, `checked_sub`, `checked_mul`, `checked_div`, `saturating_add`,
    `saturating_sub`, `saturating_mul`, `sum`, `checked_sum`, `saturating_sum`).
  - Zero-allocation typed errors (`ByteSizeError`, `ByteSizeErrorKind`, `UnitParseError`,
    `FormatError`).
- **Exact Integer Zero-Alloc Parser (`parse.blood`):**
  - `parse`, `parse_bytes`, `parse_bytes_range` — exact parity with `bytesize 2.9.0`
    (`FromStr`): pure `u64` right-to-left fractional scaling (exact for `2.01 KB`,
    `1.1 EiB`, `> 2^53` byte counts, and arbitrarily long fractions), strict `' '`/`'\t'`
    whitespace trimming/separation, all SI & IEC suffixes case-insensitively, saturating
    at `u64.MAX` on overflow.
  - `parse_checked` / `parse_bytes_checked` — same grammar with strict
    `ByteSizeErrorKind.Overflow` failure instead of saturation.
- **Bit-Exact IEEE-754 Zero-Alloc Formatters (`display.blood`):**
  - `DisplayMode` (`Iec`, `IecShort`, `Si`, `SiShort`, `IecBits`, `SiBits`) and fluent
    `Display` builder (`bs.display().iec()`, `.si()`, `.iec_short()`, `.si_short()`,
    `.iec_bits()`, `.si_bits()`, `.with_precision(p)`).
  - Zero-allocation `format_into` and `format_into_precision` using exact `f64.to_bits()`
    rational round-half-to-even arithmetic — 100% bit-for-bit identical to Rust
    `format!("{value:.precision$}")` across all boundary values (`0`, `999`, `1000`, `1023`,
    `1024`, `1_048_524`, `1_048_525`, `1_125_899_906_842_623`, `u64.MAX`) and arbitrary
    decimal precisions.
  - Convenience string helpers: `format`, `format_precision`, `to_iec_str`, `to_si_str`,
    `to_iec_short_str`, `to_si_short_str`, `to_iec_bits_str`, `to_si_bits_str`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `parse_bytes`,
  `parse_bytes_checked`, `parse_unit_bytes`, `format_into`, and `format_into_precision`
  all pass `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Verified & fuzz-hardened:** 55 tests across `bytesize_tests.blood` and
  `budget_property_tests.blood` porting every unit and regression test from
  `bytesize 2.9.0` (including Issue `#142` near-pebibyte boundary, exact fractional
  scaling, IEEE-754 half-to-even ties, carry-up into next unit, and strict whitespace
  rejection), 5 `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` property tests,
  and 2 zero-trap fuzz suites.

## Installation

Add `bytesize` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "bytesize", git: "https://github.com/Blood-Libs/bytesize", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Construct, Compare & Compute

```blood
let a: bytesize.ByteSize = bytesize.ByteSize.mb(1u64).add(bytesize.ByteSize.kb(100u64))
assert a.as_u64() == 1_100_000u64
assert bytesize.ByteSize.kib(4u64).cmp(bytesize.ByteSize.kb(4u64)) == Ordering.Greater

let minus: bytesize.ByteSize = bytesize.ByteSize.tb(1u64).sub(bytesize.ByteSize.gb(4u64))
assert minus == bytesize.ByteSize.gb(996u64)
```

### Zero-Alloc Parsing & Formatting

```blood
let sz: bytesize.ByteSize = bytesize.parse_bytes("1.5 GiB")?
assert sz.as_u64() == 1_610_612_736u64

let buf: [u8; 32] = [0u8; 32]
let n: u64 = bytesize.format_into(sz, .Iec, mut buf)?
assert std.text.from_utf8_slice(buf[0u64..n])? == "1.5 GiB"

assert bytesize.to_si_str(bytesize.ByteSize.gib(518u64)) == "556.2 GB"
assert bytesize.to_iec_short_str(bytesize.ByteSize.gib(518u64)) == "518.0G"
assert bytesize.to_si_bits_str(bytesize.ByteSize.b(512u64)) == "4.1 kb"
```

## Parity & Coverage vs Upstream `bytesize 2.9.0`

| Capability | Upstream `bytesize 2.9.0` | `bytesize` `v0.1.0` |
|---|---|---|
| SI (`KB`..`EB`) & IEC (`KIB`..`EIB`) constants + helpers | Yes | Yes (`+ B`) |
| `ByteSize` (`Copy`, `Eq`, `Ord`, `Hash`, `Default`, `ZERO`, `MAX`) | Yes | Yes (`zero()`, `max()`, `default()`) |
| `Unit` (`bytes()`, `symbol()`, case-insensitive `FromStr`) | Yes | Yes (`parse`, `parse_bytes`, zero-alloc) |
| `as_u64`, `as_kb`..`as_eib`, `as_unit`, `from_unit_checked` | Yes | Yes |
| Arithmetic (`add`, `sub`, `mul`, `div`, `checked_*`, `saturating_*`, `sum`) | Yes | Yes (`+ checked_sum`, `saturating_sum`) |
| Exact integer fractional parsing (`FromStr` / `parse_bytes`) | Yes (saturating) | Yes (saturating + `parse_checked`) |
| `Display` modes (`iec`, `iec_short`, `si`, `si_short`, `iec_bits`, `si_bits`) | Yes | Yes (`@budget(max_heap_allocs: 0)` `format_into`) |
| Arbitrary decimal precision & carry-up (`rounds_up_to_unit`) | Yes | Yes (exact `f64.to_bits()` ties-to-even) |
| `serde` / `deser` / `schemars` / `arbitrary` integrations | Optional features | Out of scope (pure core, zero external deps) |

## Known Limitations

- Optional third-party Rust ecosystem integrations (`serde`, `deser-0_10`, `schemars-1`,
  `arbitrary`) are intentionally omitted to keep `bytesize` dependency-free (`std` only).
- Width/fill/alignment padding from Rust's `core::fmt::Formatter` (`format!("{:>10}", ...)`)
  is left to callers; `format_into` writes the exact unpadded value and returns its byte length.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bytesize` 2.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`15760328168059348618`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 269-bytesize Benchmark Workload (Disk/Memory/Traffic Size Parsing & 4-Mode Formatting)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.779 ms/call | 2.910 ms/call | **Blood 3.74× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1912 KiB | 2120 KiB | -10% |
| **Native ELF binary** (stripped release) | 150.8 KiB | 331.5 KiB | -55% |
| **Release build time** (cold) | 2.2s | 2.5s | 1.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.979 ms/call | 5.182 ms/call | **Blood 5.29× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 9.8 KiB / **4.3 KiB** | 65.5 KiB / 25.9 KiB | -83% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 7.6 KiB / **4.0 KiB** | 55.9 KiB / 24.7 KiB | -84% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=55 executed=55 passed=55 failed=0 skipped=0 refused=0` (0.96s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.74× faster natively** (`0.779 ms` vs `2.910 ms`) and **Blood is 5.29× faster in WASM32** (-84% `Oz` gz), with `0 unsafe`, `caps: []`, -55% native ELF, and -10% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
