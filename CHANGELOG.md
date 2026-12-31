# Changelog

All notable changes to `bytesize` (`Blood-Libs/bytesize`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Constants (`types.blood`):** `B`, SI (`KB`..`EB`) and IEC
  (`KIB`..`EIB`) constants, top-level scaling helpers (`kb`..`eib`), `Unit` enum
  (`bytes`, `symbol`, `parse`, `parse_bytes`), `ByteSize` (`@derive(Copy, Eq, Ord, Hash, Show)`)
  with constructors (`zero`, `max`, `default`, `b`, `kb`..`eb`, `kib`..`eib`,
  `from_unit_checked`), `as_u64`/`as_kb`..`as_eib`/`as_unit`, checked/saturating/
  standard arithmetic (`add`, `sub`, `mul`, `div`, `checked_*`, `saturating_*`, `sum`,
  `checked_sum`, `saturating_sum`), and zero-allocation error types (`ByteSizeError`,
  `ByteSizeErrorKind`, `UnitParseError`, `FormatError`).
- **Zero-Allocation Exact Parser (`parse.blood`):** `parse`, `parse_bytes`,
  `parse_bytes_range`, `parse_checked`, `parse_bytes_checked`, `parse_unit`, and
  `parse_unit_bytes` with exact `u64` decimal-fraction scaling matching `bytesize 2.9.0`
  (including strict ASCII space/tab whitespace handling, arbitrarily long fractions,
  and `> 2^53` integer precision).
- **Zero-Allocation IEEE-754 Exact Formatter (`display.blood`):** `DisplayMode` and
  `Display` builder (`iec`, `iec_short`, `si`, `si_short`, `iec_bits`, `si_bits`,
  `with_precision`), zero-allocation `format_into` and `format_into_precision` using
  exact `f64.to_bits()` rational round-half-to-even arithmetic, plus `format`,
  `format_precision`, `to_iec_str`, `to_si_str`, `to_iec_short_str`, `to_si_short_str`,
  `to_iec_bits_str`, and `to_si_bits_str`.
- **Verification Suite:** 55 tests across `bytesize_tests.blood` and
  `budget_property_tests.blood` porting every unit and regression test from
  `bytesize 2.9.0`, 5 `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` property tests,
  and 2 zero-trap fuzz suites.
